---
name: whatsapp-automation
description: WhatsApp automation with Baileys API — outreach sequences, AI response classification, message dedup, rate limiting, and ops alerting.
---

# WhatsApp Automation

You are an expert in building WhatsApp automation systems using the Baileys library for business outreach and operational alerting.

## Baileys Setup

### Connection with Session Persistence

```javascript
const { makeWASocket, useMultiFileAuthState, DisconnectReason } = require('@whiskeysockets/baileys');
const { Boom } = require('@hapi/boom');

async function createClient() {
    // Persist auth state — no QR re-scan on restart
    const { state, saveCreds } = await useMultiFileAuthState('./auth_state');
    
    const sock = makeWASocket({
        auth: state,
        printQRInTerminal: true,  // For first-time setup only
        browser: ['WhatsApp Bot', 'Chrome', '110.0'],
        connectTimeoutMs: 60000,
        defaultQueryTimeoutMs: 30000,
        keepAliveIntervalMs: 25000,
        // Reduce logging noise
        logger: pino({ level: 'warn' }),
    });
    
    // Save credentials on update
    sock.ev.on('creds.update', saveCreds);
    
    // Handle disconnects with auto-reconnect
    sock.ev.on('connection.update', ({ connection, lastDisconnect }) => {
        if (connection === 'close') {
            const reason = new Boom(lastDisconnect?.error)?.output?.statusCode;
            
            if (reason === DisconnectReason.loggedOut) {
                console.error('Logged out — need to re-scan QR code');
                // Delete auth state and restart
                fs.rmSync('./auth_state', { recursive: true, force: true });
                process.exit(1);  // systemd will restart us
            } else {
                // Reconnect for any other reason
                console.log(`Disconnected (reason ${reason}), reconnecting...`);
                setTimeout(createClient, 5000);
            }
        }
        
        if (connection === 'open') {
            console.log('Connected to WhatsApp');
        }
    });
    
    return sock;
}
```

### Sending Messages with Typing Indicator

```javascript
async function sendMessage(sock, phone, text, options = {}) {
    const jid = formatPhoneToJid(phone);
    
    // Check dedup first
    if (await isDuplicate(jid, text)) {
        console.log(`Dedup: skipping duplicate message to ${phone}`);
        return { sent: false, reason: 'duplicate' };
    }
    
    // Check rate limit
    if (!rateLimiter.canSend(jid)) {
        console.log(`Rate limited: ${phone}`);
        return { sent: false, reason: 'rate_limited' };
    }
    
    try {
        // Send typing indicator (looks human)
        await sock.presenceSubscribe(jid);
        await sock.sendPresenceUpdate('composing', jid);
        
        // Wait 2-4 seconds (simulates typing)
        const typingDelay = 2000 + Math.random() * 2000;
        await new Promise(r => setTimeout(r, typingDelay));
        
        // Send the message
        const result = await sock.sendMessage(jid, { text });
        
        // Stop typing indicator
        await sock.sendPresenceUpdate('paused', jid);
        
        // Log to DB
        await logMessage(jid, text, 'sent', result.key.id);
        rateLimiter.record(jid);
        
        return { sent: true, messageId: result.key.id };
    } catch (error) {
        console.error(`Failed to send to ${phone}:`, error.message);
        return { sent: false, reason: error.message };
    }
}

function formatPhoneToJid(phone) {
    // Remove +, spaces, dashes
    const clean = phone.replace(/[+\s-]/g, '');
    return `${clean}@s.whatsapp.net`;
}
```

## Outreach Sequence Engine

```javascript
class SequenceEngine {
    constructor(sock, db) {
        this.sock = sock;
        this.db = db;
    }
    
    /**
     * Enqueue a lead into an outreach sequence.
     * Messages sent on day 0, 2, 5, 10.
     */
    async enqueue(lead, sequenceName) {
        const sequence = SEQUENCES[sequenceName];
        if (!sequence) throw new Error(`Unknown sequence: ${sequenceName}`);
        
        // Check if lead is already in a sequence
        const existing = this.db.prepare(
            'SELECT id FROM sequences WHERE phone = ? AND status = "active"'
        ).get(lead.phone);
        
        if (existing) {
            console.log(`Lead ${lead.phone} already in active sequence`);
            return;
        }
        
        this.db.prepare(`
            INSERT INTO sequences (phone, lead_data, sequence_name, current_step, status, next_send_at)
            VALUES (?, ?, ?, 0, 'active', datetime('now'))
        `).run(lead.phone, JSON.stringify(lead), sequenceName);
    }
    
    /**
     * Process all pending sequence messages.
     * Called every 5 minutes by the main loop.
     */
    async processPending() {
        const pending = this.db.prepare(`
            SELECT * FROM sequences 
            WHERE status = 'active' 
            AND next_send_at <= datetime('now')
            ORDER BY next_send_at ASC
            LIMIT 10
        `).all();
        
        for (const entry of pending) {
            const sequence = SEQUENCES[entry.sequence_name];
            const step = sequence.steps[entry.current_step];
            
            if (!step) {
                // Sequence complete
                this.db.prepare('UPDATE sequences SET status = "completed" WHERE id = ?')
                    .run(entry.id);
                continue;
            }
            
            const lead = JSON.parse(entry.lead_data);
            const message = renderTemplate(step.template, lead);
            
            const result = await sendMessage(this.sock, entry.phone, message);
            
            if (result.sent) {
                const nextStep = entry.current_step + 1;
                const nextDelay = sequence.steps[nextStep]?.delay_days || 0;
                
                this.db.prepare(`
                    UPDATE sequences SET 
                        current_step = ?,
                        next_send_at = datetime('now', '+' || ? || ' days'),
                        last_sent_at = datetime('now')
                    WHERE id = ?
                `).run(nextStep, nextDelay, entry.id);
            }
            
            // Delay between sends (rate limiting)
            await new Promise(r => setTimeout(r, 45000)); // 45 seconds between messages
        }
    }
}

const SEQUENCES = {
    'gym_outreach': {
        steps: [
            { delay_days: 0, template: 'gym_intro' },
            { delay_days: 2, template: 'gym_followup_1' },
            { delay_days: 3, template: 'gym_value_add' },
            { delay_days: 5, template: 'gym_last_chance' },
        ]
    },
    'general_b2b': {
        steps: [
            { delay_days: 0, template: 'b2b_intro' },
            { delay_days: 3, template: 'b2b_followup' },
            { delay_days: 4, template: 'b2b_breakup' },
        ]
    }
};

const TEMPLATES = {
    'gym_intro': `Hi {{name}}! I came across {{business_name}} in {{city}}.

We help fitness businesses bring in 20-30 new members per month through targeted local ads.

Would you be open to a quick 10-minute chat?`,
    
    'gym_followup_1': `Hi {{name}}, just following up on my earlier message.

Happy to share a few ideas specific to {{city}} — free, no strings attached.`,
    
    'gym_value_add': `Hi {{name}}, I put together a quick breakdown of what's working for gyms in {{city}} right now.

Want me to send it over?`,
    
    'gym_last_chance': `Hi {{name}}, looks like the timing might not be right. If you ever want to explore growing {{business_name}}'s membership, feel free to reach out.

All the best!`,
};

function renderTemplate(templateName, lead) {
    let text = TEMPLATES[templateName];
    for (const [key, value] of Object.entries(lead)) {
        text = text.replace(new RegExp(`{{${key}}}`, 'g'), value || '');
    }
    return text.trim();
}
```

## Message Deduplication

```javascript
class DedupStore {
    constructor(db) {
        this.db = db;
        db.exec(`
            CREATE TABLE IF NOT EXISTS sent_messages (
                id INTEGER PRIMARY KEY,
                jid TEXT NOT NULL,
                message_hash TEXT NOT NULL,
                sent_at TEXT DEFAULT (datetime('now')),
                UNIQUE(jid, message_hash)
            )
        `);
    }
    
    isDuplicate(jid, message) {
        const hash = crypto.createHash('md5').update(message).digest('hex');
        const existing = this.db.prepare(
            'SELECT id FROM sent_messages WHERE jid = ? AND message_hash = ?'
        ).get(jid, hash);
        return !!existing;
    }
    
    record(jid, message) {
        const hash = crypto.createHash('md5').update(message).digest('hex');
        this.db.prepare(
            'INSERT OR IGNORE INTO sent_messages (jid, message_hash) VALUES (?, ?)'
        ).run(jid, hash);
    }
}
```

## Rate Limiter

```javascript
class RateLimiter {
    constructor() {
        this.newConversations = new Map();  // date -> count
        this.messageTimestamps = [];        // global message timestamps
    }
    
    canSend(jid) {
        const today = new Date().toISOString().split('T')[0];
        
        // Check new conversation limit (20/day)
        if (this.isNewConversation(jid)) {
            const todayCount = this.newConversations.get(today) || 0;
            if (todayCount >= 20) return false;
        }
        
        // Check global message rate (30/hour)
        const oneHourAgo = Date.now() - 3600000;
        const recentMessages = this.messageTimestamps.filter(t => t > oneHourAgo);
        if (recentMessages.length >= 30) return false;
        
        return true;
    }
    
    record(jid) {
        const today = new Date().toISOString().split('T')[0];
        if (this.isNewConversation(jid)) {
            const count = this.newConversations.get(today) || 0;
            this.newConversations.set(today, count + 1);
        }
        this.messageTimestamps.push(Date.now());
    }
    
    isNewConversation(jid) {
        // Check if we've ever messaged this JID before
        // In practice, check SQLite sent_messages table
        return !this.db.prepare('SELECT 1 FROM sent_messages WHERE jid = ? LIMIT 1').get(jid);
    }
}
```

## AI Response Handler

```javascript
async function handleIncomingMessage(sock, message) {
    const jid = message.key.remoteJid;
    const text = message.message?.conversation || 
                 message.message?.extendedTextMessage?.text || '';
    
    if (!text) return;
    
    // Check if this is a response to an outreach sequence
    const activeSequence = db.prepare(
        'SELECT * FROM sequences WHERE phone = ? AND status = "active"'
    ).get(jidToPhone(jid));
    
    if (!activeSequence) return;  // Not a lead we're tracking
    
    // Classify with Gemini
    const classification = await classifyResponse(
        activeSequence.last_message,
        text
    );
    
    switch (classification.category) {
        case 'INTERESTED':
            // Stop sequence, notify human
            db.prepare('UPDATE sequences SET status = "converted" WHERE id = ?')
                .run(activeSequence.id);
            await notifySales(activeSequence, text);
            await sendMessage(sock, jidToPhone(jid),
                "Great to hear! Let me connect you with our team. They'll reach out shortly.");
            break;
            
        case 'NOT_NOW':
            // Pause sequence, schedule follow-up in 30 days
            db.prepare(`UPDATE sequences SET status = "paused", 
                next_send_at = datetime('now', '+30 days') WHERE id = ?`)
                .run(activeSequence.id);
            break;
            
        case 'REJECTED':
            // Stop sequence, mark do-not-contact
            db.prepare('UPDATE sequences SET status = "rejected" WHERE id = ?')
                .run(activeSequence.id);
            break;
            
        case 'AUTO_REPLY':
            // Ignore, continue sequence as planned
            break;
    }
    
    // Log the response
    db.prepare(`INSERT INTO responses (sequence_id, message, classification, classified_at)
        VALUES (?, ?, ?, datetime('now'))`)
        .run(activeSequence.id, text, JSON.stringify(classification));
}
```

## Alert API Endpoint

```javascript
const express = require('express');
const app = express();
app.use(express.json());

// POST /send — used by trading bots, watchdog, n8n
app.post('/send', async (req, res) => {
    const { phone, message } = req.body;
    
    if (!phone || !message) {
        return res.status(400).json({ error: 'phone and message required' });
    }
    
    // Alerts bypass rate limiting (ops-critical)
    const jid = formatPhoneToJid(phone);
    try {
        await sock.sendMessage(jid, { text: `[ALERT] ${message}` });
        res.json({ sent: true });
    } catch (error) {
        res.status(500).json({ error: error.message });
    }
});

app.listen(3001, '127.0.0.1', () => {
    console.log('WhatsApp alert API on localhost:3001');
});
```

## SQLite Schema

```sql
CREATE TABLE sequences (
    id INTEGER PRIMARY KEY,
    phone TEXT NOT NULL,
    lead_data TEXT,  -- JSON
    sequence_name TEXT NOT NULL,
    current_step INTEGER DEFAULT 0,
    status TEXT DEFAULT 'active',  -- active, paused, completed, rejected, converted
    next_send_at TEXT,
    last_sent_at TEXT,
    last_message TEXT,
    created_at TEXT DEFAULT (datetime('now'))
);

CREATE TABLE sent_messages (
    id INTEGER PRIMARY KEY,
    jid TEXT NOT NULL,
    message_hash TEXT NOT NULL,
    message_id TEXT,
    sent_at TEXT DEFAULT (datetime('now')),
    UNIQUE(jid, message_hash)
);

CREATE TABLE responses (
    id INTEGER PRIMARY KEY,
    sequence_id INTEGER REFERENCES sequences(id),
    message TEXT,
    classification TEXT,  -- JSON
    classified_at TEXT
);

CREATE INDEX idx_seq_status ON sequences(status, next_send_at);
CREATE INDEX idx_sent_jid ON sent_messages(jid);
```
