# Kominote TWOKECRYPTO
# Chapit 10: Komanse ak n8n

## 10.1 Kisa n8n Ye?

n8n se yon platfòm otomatizasyon workflow open-source ki pèmèt ou konekte aplikasyon ak sèvis diferan san kòd.

### Achitekti n8n

```
┌─────────────────────────────────────────────────────────────────┐
│                    ACHITEKTI N8N                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    N8N PLATFORM                          │   │
│  │                                                          │   │
│  │  ┌──────────┐     ┌──────────┐     ┌──────────┐        │   │
│  │  │ Trigger  │────▶│  Nodes   │────▶│  Output  │        │   │
│  │  │  (Start) │     │(Process) │     │ (Action) │        │   │
│  │  └──────────┘     └──────────┘     └──────────┘        │   │
│  │                                                          │   │
│  │  TRIGGERS:           NODES:            OUTPUTS:          │   │
│  │  • Webhook          • Transform       • Send Email       │   │
│  │  • Schedule         • Filter          • HTTP Request     │   │
│  │  • Database         • Merge           • Database         │   │
│  │  • App Events       • Split           • Slack/Discord    │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ENTEGRASYON:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐│   │
│  │  │Gmail │ │Slack │ │Notion│ │Google│ │Stripe│ │ ...  ││   │
│  │  │      │ │      │ │      │ │Sheets│ │      │ │ 400+ ││   │
│  │  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘│   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Avantaj n8n

| Karakteristik | Deskripsyon |
|--------------|-------------|
| Open Source | Kòd ouvè, gratis pou self-host |
| Visual Builder | Kreye workflow ak drag-and-drop |
| 400+ Integrasyon | Konekte ak tout sèvis popilè |
| Self-Hostable | Kontwòl total sou done ou |
| Extensible | Kreye node personnalize |
| Community | Gran kominote ak resous |

---

## 10.2 Enstale ak Konfigire

### Opsyon Enstalasyon

```
┌─────────────────────────────────────────────────────────────────┐
│                 OPSYON ENSTALASYON N8N                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  OPSYON 1: N8N CLOUD (Pi fasil)                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Ale sou n8n.io                                       │   │
│  │  2. Sign up pou yon kont                                 │   │
│  │  3. Kòmanse kreye workflow!                              │   │
│  │                                                          │   │
│  │  ✓ Pa bezwen enstalasyon                                │   │
│  │  ✓ Hosting jere pa n8n                                   │   │
│  │  ✓ Plan gratis disponib                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  OPSYON 2: DOCKER (Rekòmande pou self-host)                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  docker run -it --rm \                                   │   │
│  │    --name n8n \                                          │   │
│  │    -p 5678:5678 \                                        │   │
│  │    -v ~/.n8n:/home/node/.n8n \                          │   │
│  │    n8nio/n8n                                             │   │
│  │                                                          │   │
│  │  Aksè: http://localhost:5678                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  OPSYON 3: NPM                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  npm install n8n -g                                      │   │
│  │  n8n start                                               │   │
│  │                                                          │   │
│  │  Aksè: http://localhost:5678                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Docker Compose pou Pwodiksyon

```yaml
# docker-compose.yml
version: '3.8'

services:
  n8n:
    image: n8nio/n8n
    restart: always
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=admin
      - N8N_BASIC_AUTH_PASSWORD=sekure_password
      - N8N_HOST=n8n.lekol.ht
      - N8N_PORT=5678
      - N8N_PROTOCOL=https
      - WEBHOOK_URL=https://n8n.lekol.ht/
      - GENERIC_TIMEZONE=America/Port-au-Prince
    volumes:
      - n8n_data:/home/node/.n8n

  # PostgreSQL pou n8n
  postgres:
    image: postgres:15
    restart: always
    environment:
      - POSTGRES_USER=n8n
      - POSTGRES_PASSWORD=n8n_password
      - POSTGRES_DB=n8n
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  n8n_data:
  postgres_data:
```

### Entèfas n8n

```
┌─────────────────────────────────────────────────────────────────────────┐
│  n8n    [Workflows ▼]    [Credentials]    [Settings]         [@admin]  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                       WORKFLOW EDITOR                            │   │
│  │                                                                  │   │
│  │    ┌─────────┐      ┌─────────┐      ┌─────────┐               │   │
│  │    │ Trigger │─────▶│  Node   │─────▶│  Node   │               │   │
│  │    │ Webhook │      │Transform│      │  Email  │               │   │
│  │    └─────────┘      └─────────┘      └─────────┘               │   │
│  │                                                                  │   │
│  │                                                                  │   │
│  │                                                                  │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
│  ┌────────────────────┐  ┌─────────────────────────────────────────┐   │
│  │   NODE PALETTE     │  │   NODE SETTINGS                         │   │
│  │                    │  │                                         │   │
│  │  🔔 Triggers       │  │   Webhook                               │   │
│  │  📊 Data           │  │   HTTP Method: POST                     │   │
│  │  📧 Communication  │  │   Path: /student-registered             │   │
│  │  🗄️ Databases      │  │                                         │   │
│  │  🔧 Utilities      │  │   [Test] [Save]                         │   │
│  └────────────────────┘  └─────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 10.3 Premye Workflow Ou

### Use Case: Notifikasyon Nouvo Elèv

```
┌─────────────────────────────────────────────────────────────────┐
│         WORKFLOW: NOTIFIKASYON NOUVO ELÈV                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SENARYO:                                                      │
│  Lè yon nouvo elèv enskri, voye notifikasyon bay:              │
│  - Admin pa email                                               │
│  - Pwofesè klas la pa Slack                                    │
│  - Paran pa SMS                                                 │
│                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│  │ Webhook │───▶│Supabase │───▶│  Split  │───▶│ Actions │     │
│  │ Trigger │    │Get Data │    │         │    │         │     │
│  └─────────┘    └─────────┘    └─────────┘    └────┬────┘     │
│                                                     │          │
│                       ┌─────────────────────────────┤          │
│                       │             │               │          │
│                       ▼             ▼               ▼          │
│                 ┌─────────┐  ┌─────────┐    ┌─────────┐       │
│                 │  Email  │  │  Slack  │    │   SMS   │       │
│                 │ (Admin) │  │(Teacher)│    │(Parent) │       │
│                 └─────────┘  └─────────┘    └─────────┘       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Etap 1: Webhook Trigger

```json
// Konfigirasyon Webhook Node
{
  "node": "Webhook",
  "parameters": {
    "httpMethod": "POST",
    "path": "new-student",
    "responseMode": "onReceived",
    "responseData": "allEntries"
  }
}

// Done ki vini nan webhook (de Supabase)
{
  "type": "INSERT",
  "table": "students",
  "record": {
    "id": "uuid-123",
    "first_name": "Jean",
    "last_name": "Pierre",
    "class_id": "uuid-class",
    "parent_id": "uuid-parent"
  }
}
```

### Etap 2: Jwenn Done Adisyonèl

```json
// Konfigirasyon Supabase Node
{
  "node": "Supabase",
  "parameters": {
    "operation": "get",
    "tableId": "students",
    "filters": {
      "id": "={{ $json.record.id }}"
    },
    "options": {
      "select": "*, class:classes(*), parent:parents(*)"
    }
  }
}
```

### Etap 3: Voye Notifikasyon

```
┌─────────────────────────────────────────────────────────────────┐
│               NODE CONFIGURATIONS                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  EMAIL NODE (Admin):                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  To: admin@lekol.ht                                      │   │
│  │  Subject: Nouvo Elèv: {{ $json.first_name }}             │   │
│  │  Body:                                                   │   │
│  │    Bonjou Admin,                                         │   │
│  │                                                          │   │
│  │    Yon nouvo elèv enskri:                               │   │
│  │    Non: {{ $json.first_name }} {{ $json.last_name }}    │   │
│  │    Klas: {{ $json.class.name }}                         │   │
│  │    Paran: {{ $json.parent.first_name }}                 │   │
│  │                                                          │   │
│  │    Mèsi,                                                 │   │
│  │    Sistèm Lekòl                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  SLACK NODE (Teacher):                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Channel: #klas-{{ $json.class.name }}                  │   │
│  │  Message:                                                │   │
│  │    🎓 *Nouvo Elèv nan Klas Ou!*                         │   │
│  │    Non: {{ $json.first_name }} {{ $json.last_name }}    │   │
│  │    Dat: {{ $now.format('DD/MM/YYYY') }}                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  SMS NODE (Twilio - Parent):                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  To: {{ $json.parent.phone }}                           │   │
│  │  Body:                                                   │   │
│  │    Lekol ABC: {{ $json.first_name }} byen enskri        │   │
│  │    nan klas {{ $json.class.name }}. Byenveni!           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 10.4 Node Fondamantal yo

### Kategori Node

```
┌─────────────────────────────────────────────────────────────────┐
│                    KATEGORI NODE N8N                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  🔔 TRIGGERS (Deklanche workflow)                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Webhook      - Resevwa HTTP requests                  │   │
│  │  • Schedule     - Egzekite sou orè (cron)               │   │
│  │  • Database     - Lè done chanje                        │   │
│  │  • Email        - Lè imèl resevwa                       │   │
│  │  • App Trigger  - Events nan apps (Slack, etc.)         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  📊 DATA TRANSFORMATION                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Set          - Mete/modifye valè                     │   │
│  │  • Code         - JavaScript/Python personnalize        │   │
│  │  • IF           - Kondisyon                             │   │
│  │  • Switch       - Miltip branch                         │   │
│  │  • Merge        - Konbine done                          │   │
│  │  • Split        - Separe done                           │   │
│  │  • Filter       - Filtre done                           │   │
│  │  • Sort         - Trie done                             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  📧 COMMUNICATION                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Email Send   - Voye imèl (SMTP, Gmail, etc.)         │   │
│  │  • Slack        - Mesaj Slack                           │   │
│  │  • Discord      - Mesaj Discord                         │   │
│  │  • Twilio       - SMS ak apèl                           │   │
│  │  • Telegram     - Mesaj Telegram                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  🗄️ DATABASES                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Supabase     - Tout operasyon Supabase               │   │
│  │  • PostgreSQL   - Requèt SQL dirèk                      │   │
│  │  • MySQL        - Requèt MySQL                          │   │
│  │  • MongoDB      - Dokiman MongoDB                       │   │
│  │  • Redis        - Cache ak keys                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  🔧 UTILITIES                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • HTTP Request - Apèl API ekstèn                       │   │
│  │  • Wait         - Poz/delay                             │   │
│  │  • Date & Time  - Manipilasyon dat                      │   │
│  │  • Crypto       - Chifre/dechifre                       │   │
│  │  • Error        - Jere erè                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Node Expressions

```
┌─────────────────────────────────────────────────────────────────┐
│                 N8N EXPRESSIONS                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  AKSÈ DONE:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  {{ $json.fieldName }}      - Champ nan item aktyèl     │   │
│  │  {{ $json.nested.field }}   - Champ nested              │   │
│  │  {{ $json.array[0] }}       - Premye eleman array       │   │
│  │  {{ $('NodeName').item }}   - Done de yon lòt node      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  FONKSYON BUILT-IN:                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  {{ $now }}                 - Dat/tan aktyèl            │   │
│  │  {{ $today }}               - Dat jodi a                │   │
│  │  {{ $now.format('YYYY-MM-DD') }} - Fòmate dat           │   │
│  │  {{ $json.name.toUpperCase() }}  - Majiskil             │   │
│  │  {{ $json.items.length }}   - Kantite eleman            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  KONDISYON:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  {{ $json.status === 'active' }}                        │   │
│  │  {{ $json.score >= 60 ? 'Pass' : 'Fail' }}              │   │
│  │  {{ $json.role === 'admin' || $json.role === 'teacher'}}│   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  EGZANP PRATIK (Lekòl):                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // Mwayèn elèv                                         │   │
│  │  {{ ($json.grades.reduce((s,g) => s+g.score, 0) /       │   │
│  │      $json.grades.length).toFixed(2) }}                 │   │
│  │                                                          │   │
│  │  // Estati prezans                                      │   │
│  │  {{ $json.status === 'absent' ? '❌' : '✅' }}          │   │
│  │                                                          │   │
│  │  // Non konplè                                          │   │
│  │  {{ $json.first_name + ' ' + $json.last_name }}        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 10.5 Rezime Chapit

### Pwen Kle yo

```
┌─────────────────────────────────────────────────────────────────┐
│                      REZIME CHAPIT 10                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ✓ N8N                                                         │
│    • Platfòm otomatizasyon open-source                         │
│    • Visual workflow builder                                   │
│    • 400+ integrasyon disponib                                 │
│                                                                 │
│  ✓ ENSTALASYON                                                 │
│    • n8n Cloud (pi fasil)                                      │
│    • Docker (rekòmande pou self-host)                          │
│    • NPM pou devlopman                                         │
│                                                                 │
│  ✓ PREMYE WORKFLOW                                             │
│    • Webhook trigger                                           │
│    • Data transformation                                       │
│    • Multi-channel notifications                               │
│                                                                 │
│  ✓ NODE FONDAMANTAL                                            │
│    • Triggers (Webhook, Schedule, Database)                    │
│    • Data (Set, Code, IF, Merge)                              │
│    • Communication (Email, Slack, SMS)                         │
│    • Databases (Supabase, PostgreSQL)                          │
│                                                                 │
│  ✓ USE CASE: SISTÈM LEKÒL                                      │
│    • Notifikasyon nouvo elèv                                  │
│    • Multi-channel (email, Slack, SMS)                         │
│    • Expressions pou done dinamik                             │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  📚 CHAPIT PWOCHEN: Workflow Avanse nan n8n                    │
└─────────────────────────────────────────────────────────────────┘
```

### Egzèsis Pratik

1. **Egzèsis 1**: Kreye yon workflow ki voye rapèl chak maten a 8è
2. **Egzèsis 2**: Mete webhook pou resevwa done de Supabase
3. **Egzèsis 3**: Kreye notifikasyon multi-channel (email + Slack)
4. **Egzèsis 4**: Itilize expressions pou fòmate mesaj dinamik

---

*Pwochen Chapit: Workflow Avanse nan n8n - Kondisyon, Loop, ak Erè*
