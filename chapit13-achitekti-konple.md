# Kominote TWOKECRYPTO
# Chapit 13: Achitekti Konplè

## 13.1 Konekte Tout Zouti yo

### Achitekti Sistèm Lekòl Otonòm

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                 ACHITEKTI SISTÈM LEKÒL OTONÒM                               │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │                         ITILIZATÈ                                   │    │
│  │    [Admin]        [Pwofesè]        [Paran]        [Elèv]           │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                    │                                        │
│                                    ▼                                        │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │                    LOVABLE (Frontend)                               │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │    │
│  │  │  Dashboard   │  │   Forms &    │  │   Reports    │             │    │
│  │  │   Admin      │  │   CRUD       │  │   Views      │             │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘             │    │
│  │                                                                     │    │
│  │  Stack: React + TypeScript + Tailwind + shadcn/ui + TanStack       │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                    │                                        │
│           ┌────────────────────────┼────────────────────────┐              │
│           │                        │                        │              │
│           ▼                        ▼                        ▼              │
│  ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐        │
│  │   SUPABASE      │    │   SUPABASE      │    │   SUPABASE      │        │
│  │   Database      │    │   Auth          │    │   Storage       │        │
│  │   (PostgreSQL)  │    │   (GoTrue)      │    │   (S3)          │        │
│  └────────┬────────┘    └─────────────────┘    └─────────────────┘        │
│           │                                                                 │
│           │  Webhooks / Triggers                                            │
│           │                                                                 │
│           ▼                                                                 │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │                         N8N (Automation)                            │    │
│  │                                                                     │    │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │    │
│  │  │ Notifications│  │ AI Analysis  │  │   Reports    │             │    │
│  │  │   Engine     │  │   Engine     │  │   Generator  │             │    │
│  │  └──────────────┘  └──────────────┘  └──────────────┘             │    │
│  │                                                                     │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│           │                                                                 │
│           ▼                                                                 │
│  ┌────────────────────────────────────────────────────────────────────┐    │
│  │                    EXTERNAL SERVICES                                │    │
│  │  [Email]  [SMS/Twilio]  [Slack]  [OpenAI/Claude]  [PDF Gen]       │    │
│  └────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Koneksyon ant Konpozan yo

```
┌─────────────────────────────────────────────────────────────────┐
│              FLÒT KONEKSYON                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  LOVABLE → SUPABASE:                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Supabase JS Client (REST API)                        │   │
│  │  • Realtime Subscriptions (WebSocket)                   │   │
│  │  • Auth Session Management                              │   │
│  │  • Storage File Upload/Download                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  SUPABASE → N8N:                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Database Webhooks (INSERT/UPDATE/DELETE)             │   │
│  │  • Edge Functions → HTTP Calls                          │   │
│  │  • Scheduled Polling (fallback)                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  N8N → EXTERNAL:                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • REST APIs (Email, SMS, etc.)                         │   │
│  │  • OpenAI/Claude API                                    │   │
│  │  • Webhook callbacks to Supabase                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  N8N → LOVABLE (Indirect):                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Update Supabase → Realtime → Lovable                 │   │
│  │  • Edge Function Calls                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 13.2 Flòt Done ant Sistèm yo

### Egzanp: Antre Nòt → Notifikasyon

```
┌─────────────────────────────────────────────────────────────────┐
│       FLÒT DONE: NÒT NOUVO → NOTIFIKASYON PARAN                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. PWOFESÈ ANTRE NÒT                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Lovable Form → supabase.from('grades').insert({...})   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  2. SUPABASE TRIGGER                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Database Trigger → HTTP POST to n8n webhook            │   │
│  │  Payload: { type: 'INSERT', table: 'grades', record }   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  3. N8N WORKFLOW                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  a. Webhook resevwa done                                │   │
│  │  b. Query Supabase pou jwenn elèv + paran info         │   │
│  │  c. AI jenere feedback pèsonalize                      │   │
│  │  d. Save feedback nan Supabase                         │   │
│  │  e. Voye email/SMS bay paran                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  4. REALTIME UPDATE                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Supabase update → Realtime → Lovable re-render        │   │
│  │  Paran wè notifikasyon nan app                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Data Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                    DATA FLOW DIAGRAM                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│     LOVABLE                SUPABASE                N8N          │
│        │                      │                     │           │
│   ┌────┴────┐           ┌────┴────┐          ┌────┴────┐      │
│   │ INSERT  │──────────▶│  DB     │─────────▶│ Webhook │      │
│   │ Grade   │           │ Trigger │          │ Receive │      │
│   └─────────┘           └─────────┘          └────┬────┘      │
│                                                    │           │
│                              ┌──────────────────────┘           │
│                              │                                  │
│                              ▼                                  │
│                         ┌─────────┐                            │
│                         │  Query  │                            │
│                         │Supabase │                            │
│                         └────┬────┘                            │
│                              │                                  │
│        ┌─────────────────────┴─────────────────────┐           │
│        │                                           │           │
│        ▼                                           ▼           │
│   ┌─────────┐                               ┌─────────┐       │
│   │   AI    │                               │  Send   │       │
│   │Feedback │                               │  Email  │       │
│   └────┬────┘                               └─────────┘       │
│        │                                                       │
│        ▼                                                       │
│   ┌─────────┐           ┌─────────┐                           │
│   │  Save   │──────────▶│Realtime │                           │
│   │Feedback │           │ Update  │                           │
│   └─────────┘           └────┬────┘                           │
│                              │                                  │
│        ┌─────────────────────┘                                  │
│        │                                                        │
│        ▼                                                        │
│   ┌─────────┐                                                  │
│   │ Lovable │                                                  │
│   │ Re-render│                                                  │
│   └─────────┘                                                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 13.3 Sekirite End-to-End

### Layer Sekirite

```
┌─────────────────────────────────────────────────────────────────┐
│                 LAYER SEKIRITE                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  LAYER 1: NETWORK                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • HTTPS everywhere (TLS 1.3)                           │   │
│  │  • DNS Security                                          │   │
│  │  • DDoS Protection (Cloudflare)                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  LAYER 2: APPLICATION                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Supabase Auth (JWT tokens)                           │   │
│  │  • Session management                                    │   │
│  │  • CORS configuration                                    │   │
│  │  • Rate limiting                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  LAYER 3: DATABASE                                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Row Level Security (RLS)                             │   │
│  │  • Role-based access                                     │   │
│  │  • Encrypted at rest                                     │   │
│  │  • Audit logging                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  LAYER 4: AUTOMATION                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • n8n Basic Auth / API Keys                            │   │
│  │  • Webhook secrets                                       │   │
│  │  • Environment variables                                 │   │
│  │  • Credential encryption                                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Webhook Security

```
┌─────────────────────────────────────────────────────────────────┐
│              WEBHOOK SECURITY                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. SIGNATURE VERIFICATION                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │  // n8n Code Node: Verify Webhook Signature             │   │
│  │  const crypto = require('crypto');                      │   │
│  │  const secret = process.env.WEBHOOK_SECRET;             │   │
│  │                                                          │   │
│  │  const signature = $input.item.json.headers['x-signature'];│  │
│  │  const body = JSON.stringify($input.item.json.body);    │   │
│  │                                                          │   │
│  │  const expectedSig = crypto                             │   │
│  │    .createHmac('sha256', secret)                        │   │
│  │    .update(body)                                        │   │
│  │    .digest('hex');                                      │   │
│  │                                                          │   │
│  │  if (signature !== expectedSig) {                       │   │
│  │    throw new Error('Invalid webhook signature');        │   │
│  │  }                                                       │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  2. IP WHITELIST                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Supabase IP ranges only allowed to call n8n webhooks   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  3. RATE LIMITING                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Max 100 requests/minute per webhook endpoint           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Environment Variables Security

```
┌─────────────────────────────────────────────────────────────────┐
│         JESYON ENVIRONMENT VARIABLES                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  LOVABLE (.env)                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  # Piblik (VITE_ prefix)                                │   │
│  │  VITE_SUPABASE_URL=https://xxx.supabase.co              │   │
│  │  VITE_SUPABASE_ANON_KEY=eyJ...                          │   │
│  │                                                          │   │
│  │  # JAMÈ nan frontend!                                   │   │
│  │  # SUPABASE_SERVICE_KEY (backend only)                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  SUPABASE (Dashboard > Settings > Secrets)                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  WEBHOOK_SECRET=random_string_256_bits                  │   │
│  │  N8N_WEBHOOK_URL=https://n8n.lekol.ht/webhook/...       │   │
│  │  EMAIL_API_KEY=re_...                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  N8N (Credentials + Environment)                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  SUPABASE_URL=https://xxx.supabase.co                   │   │
│  │  SUPABASE_SERVICE_KEY=eyJ... (service role!)            │   │
│  │  OPENAI_API_KEY=sk-...                                  │   │
│  │  TWILIO_ACCOUNT_SID=AC...                               │   │
│  │  TWILIO_AUTH_TOKEN=...                                  │   │
│  │  RESEND_API_KEY=re_...                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ⚠️ RÈGL ENPÒTAN:                                              │
│  • Pa janm commit .env files                                   │
│  • Itilize sekrè diferan pou dev/staging/prod                 │
│  • Rotate keys regilyèman                                     │
│  • Audit access logs                                          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 13.4 Monitoran ak Logging

### Logging Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                 LOGGING ARCHITECTURE                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    LOG SOURCES                           │   │
│  │                                                          │   │
│  │  LOVABLE          SUPABASE           N8N                │   │
│  │  ┌──────┐        ┌──────┐          ┌──────┐            │   │
│  │  │Error │        │Query │          │Work- │            │   │
│  │  │Logs  │        │Logs  │          │flows │            │   │
│  │  └──┬───┘        └──┬───┘          └──┬───┘            │   │
│  │     │               │                  │                │   │
│  │     └───────────────┴──────────────────┘                │   │
│  │                     │                                    │   │
│  └─────────────────────┼────────────────────────────────────┘   │
│                        │                                        │
│                        ▼                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │               CENTRALIZED LOGGING                        │   │
│  │                                                          │   │
│  │  ┌──────────────────────────────────────────────────┐   │   │
│  │  │              Supabase Table: logs                 │   │   │
│  │  │                                                   │   │   │
│  │  │  id | source | level | message | metadata | time │   │   │
│  │  │  ───┼────────┼───────┼─────────┼──────────┼──────│   │   │
│  │  │  1  │lovable │ error │ ...     │ {...}    │ ...  │   │   │
│  │  │  2  │supabase│ info  │ ...     │ {...}    │ ...  │   │   │
│  │  │  3  │ n8n    │ warn  │ ...     │ {...}    │ ...  │   │   │
│  │  │                                                   │   │   │
│  │  └──────────────────────────────────────────────────┘   │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                        │                                        │
│                        ▼                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    ALERTING                              │   │
│  │                                                          │   │
│  │  [Errors > 10/min] ──▶ Slack Alert                      │   │
│  │  [Workflow Failed] ──▶ Email Admin                      │   │
│  │  [Security Event]  ──▶ SMS + Email                      │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Logging Table Schema

```sql
-- Tab pou logs santralize
CREATE TABLE logs (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  source VARCHAR(50) NOT NULL, -- 'lovable', 'supabase', 'n8n', 'edge_function'
  level VARCHAR(20) NOT NULL, -- 'debug', 'info', 'warn', 'error', 'critical'
  message TEXT NOT NULL,
  metadata JSONB DEFAULT '{}',
  user_id UUID REFERENCES auth.users(id),
  session_id VARCHAR(100),
  ip_address INET,
  user_agent TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Index pou rechèch rapid
CREATE INDEX idx_logs_source ON logs(source);
CREATE INDEX idx_logs_level ON logs(level);
CREATE INDEX idx_logs_created ON logs(created_at DESC);
CREATE INDEX idx_logs_user ON logs(user_id);

-- Policy pou admin sèlman
ALTER TABLE logs ENABLE ROW LEVEL SECURITY;

CREATE POLICY "Only admins can read logs"
ON logs FOR SELECT
TO authenticated
USING (
  EXISTS (
    SELECT 1 FROM profiles
    WHERE profiles.id = auth.uid()
    AND profiles.role = 'admin'
  )
);
```

### Monitoring Dashboard

```
┌─────────────────────────────────────────────────────────────────┐
│         MONITORING DASHBOARD - ADMIN VIEW                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SYSTEM STATUS                          LAST 24 HOURS          │
│  ┌────────────────────────────────┐    ┌────────────────────┐  │
│  │  Lovable:    ✅ Online          │    │ API Calls: 15,234  │  │
│  │  Supabase:   ✅ Online          │    │ Errors:    23      │  │
│  │  n8n:        ✅ Online          │    │ Workflows: 456     │  │
│  │  Email:      ✅ Online          │    │ Emails:    789     │  │
│  └────────────────────────────────┘    └────────────────────┘  │
│                                                                 │
│  WORKFLOW EXECUTIONS                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  █████████████████████████████████░░░░  Success: 95%    │   │
│  │  ███░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  Failed:  5%     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  RECENT ERRORS                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  [ERROR] 10:45 - n8n - Email send failed: Invalid addr  │   │
│  │  [WARN]  10:30 - supabase - RLS policy denied           │   │
│  │  [ERROR] 10:15 - lovable - Network timeout              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  PERFORMANCE METRICS                                           │
│  ┌────────────────────┐  ┌────────────────────┐               │
│  │ Avg Response: 145ms│  │ DB Connections: 12 │               │
│  │ P95 Response: 350ms│  │ Active Users: 89   │               │
│  └────────────────────┘  └────────────────────┘               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 13.5 Rezime Chapit

### Pwen Kle yo

```
┌─────────────────────────────────────────────────────────────────┐
│                      REZIME CHAPIT 13                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ✓ ACHITEKTI KONPLÈ                                            │
│    • Lovable (Frontend) → Supabase (Backend) → n8n (Auto)     │
│    • Koneksyon via REST, WebSocket, Webhooks                   │
│    • External services integration                              │
│                                                                 │
│  ✓ FLÒT DONE                                                   │
│    • Event-driven architecture                                 │
│    • Realtime updates via subscriptions                        │
│    • Asynchronous processing via n8n                           │
│                                                                 │
│  ✓ SEKIRITE END-TO-END                                         │
│    • Network: HTTPS, DDoS protection                           │
│    • Application: JWT, CORS, Rate limiting                     │
│    • Database: RLS, encryption                                 │
│    • Automation: Webhook secrets, credentials                  │
│                                                                 │
│  ✓ MONITORAN AK LOGGING                                        │
│    • Centralized logging table                                 │
│    • Real-time alerting                                        │
│    • Performance metrics                                        │
│    • Admin dashboard                                            │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  📚 CHAPIT PWOCHEN: Pwojè Pratik - Sistèm Lekòl Konplè        │
└─────────────────────────────────────────────────────────────────┘
```

---

*Pwochen Chapit: Pwojè Pratik - Sistèm Jesyon Lekòl Otonòm Konplè*
