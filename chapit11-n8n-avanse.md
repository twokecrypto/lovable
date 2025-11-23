# Kominote TWOKECRYPTO
# Chapit 11: Workflow Avanse nan n8n

## 11.1 Lojik Kondisyonèl

### IF Node

```
┌─────────────────────────────────────────────────────────────────┐
│                    IF NODE - KONDISYON                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │                    ┌─────────┐                          │   │
│  │       Input ──────▶│   IF    │                          │   │
│  │                    │  Node   │                          │   │
│  │                    └────┬────┘                          │   │
│  │                         │                               │   │
│  │            ┌────────────┴────────────┐                  │   │
│  │            │                         │                  │   │
│  │       condition                  condition              │   │
│  │         TRUE                       FALSE                │   │
│  │            │                         │                  │   │
│  │            ▼                         ▼                  │   │
│  │      ┌─────────┐               ┌─────────┐             │   │
│  │      │ Action  │               │ Action  │             │   │
│  │      │   A     │               │   B     │             │   │
│  │      └─────────┘               └─────────┘             │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Use Case: Alèt Prezans

```
┌─────────────────────────────────────────────────────────────────┐
│         WORKFLOW: ALÈT PREZANS ELÈV                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SENARYO:                                                      │
│  Si yon elèv make kòm ABSAN, voye alèt bay paran.              │
│  Si elèv la AN RETA, voye notifikasyon pi lejè.                │
│  Si elèv la PREZAN, pa fè anyen.                               │
│                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                    │
│  │Supabase │───▶│Get Full │───▶│ Switch  │                    │
│  │ Trigger │    │  Data   │    │ Status  │                    │
│  └─────────┘    └─────────┘    └────┬────┘                    │
│                                      │                         │
│                 ┌────────────────────┼────────────────┐        │
│                 │                    │                │        │
│            status=absent       status=late      status=present │
│                 │                    │                │        │
│                 ▼                    ▼                ▼        │
│           ┌─────────┐          ┌─────────┐      ┌─────────┐   │
│           │Urgent   │          │  Soft   │      │No Action│   │
│           │ Alert   │          │ Notice  │      │ (Stop)  │   │
│           │Email+SMS│          │Email    │      └─────────┘   │
│           └─────────┘          └─────────┘                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Switch Node Configuration

```json
// Switch Node pou Estati Prezans
{
  "node": "Switch",
  "parameters": {
    "dataPropertyName": "status",
    "rules": [
      {
        "value": "absent",
        "output": 0  // Premye output
      },
      {
        "value": "late",
        "output": 1  // Dezyèm output
      },
      {
        "value": "excused",
        "output": 2  // Twazyèm output
      }
    ],
    "fallbackOutput": 3  // Default (present)
  }
}
```

### IF pou Nòt Elèv

```
┌─────────────────────────────────────────────────────────────────┐
│         WORKFLOW: ALÈT NÒT FÈB                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SENARYO:                                                      │
│  Si mwayèn elèv < 60, voye alèt pou rankontre ak paran        │
│  Si mwayèn 60-70, voye rapèl pou etidye plis                  │
│  Si mwayèn > 70, voye felisitasyon                            │
│                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                    │
│  │Schedule │───▶│Get All  │───▶│Calculate│                    │
│  │ Weekly  │    │Students │    │ Average │                    │
│  └─────────┘    └─────────┘    └────┬────┘                    │
│                                      │                         │
│                                      ▼                         │
│                               ┌─────────┐                      │
│                               │   IF    │                      │
│                               │avg < 60 │                      │
│                               └────┬────┘                      │
│                        ┌───────────┴───────────┐               │
│                        │ TRUE                  │ FALSE         │
│                        ▼                       ▼               │
│                  ┌─────────┐            ┌─────────┐           │
│                  │ Urgent  │            │   IF    │           │
│                  │ Meeting │            │avg < 70 │           │
│                  │ Request │            └────┬────┘           │
│                  └─────────┘       ┌─────────┴─────────┐      │
│                                    │ TRUE             │ FALSE │
│                                    ▼                  ▼       │
│                              ┌─────────┐        ┌─────────┐   │
│                              │ Study   │        │ Congrats│   │
│                              │ Reminder│        │ Message │   │
│                              └─────────┘        └─────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 11.2 Loop ak Iterasyon

### Split In Batches

```
┌─────────────────────────────────────────────────────────────────┐
│              SPLIT IN BATCHES - ITERASYON                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  PWOBLÈM: Ou gen 500 elèv, men ou pa ka voye                   │
│  500 imèl anmenmtan (rate limit).                              │
│                                                                 │
│  SOLISYON: Split in batches de 50                              │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │  Input: 500 students                                    │   │
│  │            │                                             │   │
│  │            ▼                                             │   │
│  │     ┌─────────────┐                                     │   │
│  │     │   Split In  │                                     │   │
│  │     │   Batches   │                                     │   │
│  │     │  (size: 50) │                                     │   │
│  │     └──────┬──────┘                                     │   │
│  │            │                                             │   │
│  │  ┌─────────┼─────────┬─────────┬─────────┐             │   │
│  │  │         │         │         │         │             │   │
│  │  ▼         ▼         ▼         ▼         ▼             │   │
│  │ Batch 1  Batch 2  Batch 3   ...      Batch 10          │   │
│  │ (1-50)  (51-100) (101-150)         (451-500)           │   │
│  │  │         │         │         │         │             │   │
│  │  └─────────┴─────────┴─────────┴─────────┘             │   │
│  │                      │                                  │   │
│  │                      ▼                                  │   │
│  │               ┌─────────────┐                          │   │
│  │               │ Send Email  │                          │   │
│  │               │  (per item) │                          │   │
│  │               └─────────────┘                          │   │
│  │                      │                                  │   │
│  │                      ▼                                  │   │
│  │               ┌─────────────┐                          │   │
│  │               │    Wait     │                          │   │
│  │               │  (1 second) │                          │   │
│  │               └─────────────┘                          │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Workflow: Rapò Mansyèl Tout Elèv

```
┌─────────────────────────────────────────────────────────────────┐
│         WORKFLOW: RAPÒ MANSYÈL                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│  │Schedule │───▶│Get All  │───▶│  Loop   │───▶│Generate │     │
│  │ Monthly │    │Students │    │ (Each)  │    │ Report  │     │
│  └─────────┘    └─────────┘    └─────────┘    └────┬────┘     │
│                                                     │          │
│                       ┌─────────────────────────────┘          │
│                       │                                         │
│                       ▼                                         │
│                 ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│                 │Get Grades│──▶│Calculate│───▶│Generate │     │
│                 │& Attend │    │ Stats   │    │  PDF    │     │
│                 └─────────┘    └─────────┘    └────┬────┘     │
│                                                     │          │
│                       ┌─────────────────────────────┘          │
│                       │                                         │
│                       ▼                                         │
│                 ┌─────────┐    ┌─────────┐                     │
│                 │ Upload  │───▶│  Send   │                     │
│                 │ Storage │    │  Email  │                     │
│                 └─────────┘    └─────────┘                     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Code Node pou Kalkil

```javascript
// Code Node: Kalkile estatistik elèv
const student = $input.item.json;

// Kalkile mwayèn nòt
const grades = student.grades || [];
const totalScore = grades.reduce((sum, g) => sum + g.score, 0);
const averageGrade = grades.length > 0
  ? (totalScore / grades.length).toFixed(2)
  : 0;

// Kalkile prezans
const attendance = student.attendance || [];
const totalDays = attendance.length;
const presentDays = attendance.filter(a => a.status === 'present').length;
const attendanceRate = totalDays > 0
  ? ((presentDays / totalDays) * 100).toFixed(1)
  : 100;

// Detèmine estati
let status = 'Good';
if (averageGrade < 60 || attendanceRate < 80) {
  status = 'Needs Attention';
} else if (averageGrade >= 85 && attendanceRate >= 95) {
  status = 'Excellent';
}

return {
  json: {
    student_id: student.id,
    student_name: `${student.first_name} ${student.last_name}`,
    class_name: student.class?.name,
    parent_email: student.parent?.email,
    average_grade: parseFloat(averageGrade),
    attendance_rate: parseFloat(attendanceRate),
    status: status,
    grades_detail: grades,
    report_date: new Date().toISOString()
  }
};
```

---

## 11.3 Jesyon Erè

### Error Handling Pattern

```
┌─────────────────────────────────────────────────────────────────┐
│                    ERROR HANDLING                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │  ┌─────────┐    ┌─────────┐    ┌─────────┐             │   │
│  │  │ Trigger │───▶│  Node   │───▶│  Node   │──── SUCCESS │   │
│  │  └─────────┘    └─────────┘    └─────────┘             │   │
│  │                      │              │                   │   │
│  │                      │              │                   │   │
│  │                 ┌────┴────┐    ┌────┴────┐             │   │
│  │                 │  ERROR  │    │  ERROR  │             │   │
│  │                 └────┬────┘    └────┬────┘             │   │
│  │                      │              │                   │   │
│  │                      └──────┬───────┘                   │   │
│  │                             │                           │   │
│  │                             ▼                           │   │
│  │                       ┌─────────┐                       │   │
│  │                       │  Error  │                       │   │
│  │                       │ Handler │                       │   │
│  │                       └────┬────┘                       │   │
│  │                            │                            │   │
│  │              ┌─────────────┼─────────────┐             │   │
│  │              │             │             │             │   │
│  │              ▼             ▼             ▼             │   │
│  │         ┌─────────┐  ┌─────────┐   ┌─────────┐        │   │
│  │         │  Log    │  │  Alert  │   │  Retry  │        │   │
│  │         │  Error  │  │  Admin  │   │  Logic  │        │   │
│  │         └─────────┘  └─────────┘   └─────────┘        │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Error Workflow

```
┌─────────────────────────────────────────────────────────────────┐
│         WORKFLOW: ERROR HANDLER                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│  │ Error   │───▶│ Extract │───▶│  Log    │───▶│  Send   │     │
│  │ Trigger │    │ Details │    │to Table │    │  Alert  │     │
│  └─────────┘    └─────────┘    └─────────┘    └─────────┘     │
│                                                                 │
│  ERROR DETAILS EXTRACTED:                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  {                                                       │   │
│  │    "workflow_name": "Send Report",                      │   │
│  │    "node_name": "Email Send",                           │   │
│  │    "error_message": "Invalid email address",            │   │
│  │    "error_time": "2024-01-15T10:30:00Z",               │   │
│  │    "input_data": { ... },                               │   │
│  │    "execution_id": "abc123"                             │   │
│  │  }                                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  TABLE LOG (Supabase):                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  CREATE TABLE workflow_errors (                         │   │
│  │    id UUID PRIMARY KEY,                                 │   │
│  │    workflow_name TEXT,                                  │   │
│  │    node_name TEXT,                                      │   │
│  │    error_message TEXT,                                  │   │
│  │    input_data JSONB,                                    │   │
│  │    resolved BOOLEAN DEFAULT false,                      │   │
│  │    created_at TIMESTAMPTZ DEFAULT NOW()                 │   │
│  │  );                                                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Retry Logic

```javascript
// Code Node: Retry with exponential backoff
const maxRetries = 3;
const baseDelay = 1000; // 1 sekond

async function retryOperation(operation, retries = 0) {
  try {
    return await operation();
  } catch (error) {
    if (retries >= maxRetries) {
      throw error;
    }

    const delay = baseDelay * Math.pow(2, retries);
    await new Promise(resolve => setTimeout(resolve, delay));

    return retryOperation(operation, retries + 1);
  }
}

// Itilizasyon
try {
  const result = await retryOperation(async () => {
    // Operation ki ka echwe
    return await sendEmail(data);
  });

  return { json: { success: true, result } };
} catch (error) {
  return {
    json: {
      success: false,
      error: error.message,
      retries_attempted: maxRetries
    }
  };
}
```

---

## 11.4 Webhook ak Trigger

### Supabase Database Trigger

```
┌─────────────────────────────────────────────────────────────────┐
│              SUPABASE → N8N WEBHOOK                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ETAP 1: Kreye Webhook nan n8n                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  URL: https://n8n.lekol.ht/webhook/attendance-changed   │   │
│  │  Method: POST                                            │   │
│  │  Auth: Header Auth (Bearer Token)                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ETAP 2: Konfigire Database Webhook nan Supabase               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  -- SQL pou webhook                                      │   │
│  │  CREATE OR REPLACE FUNCTION notify_attendance_change()   │   │
│  │  RETURNS TRIGGER AS $$                                   │   │
│  │  BEGIN                                                   │   │
│  │    PERFORM net.http_post(                               │   │
│  │      url := 'https://n8n.lekol.ht/webhook/attendance',  │   │
│  │      body := json_build_object(                         │   │
│  │        'type', TG_OP,                                   │   │
│  │        'table', TG_TABLE_NAME,                          │   │
│  │        'record', NEW,                                   │   │
│  │        'old_record', OLD                                │   │
│  │      )::text                                            │   │
│  │    );                                                    │   │
│  │    RETURN NEW;                                          │   │
│  │  END;                                                    │   │
│  │  $$ LANGUAGE plpgsql;                                   │   │
│  │                                                          │   │
│  │  CREATE TRIGGER on_attendance_change                    │   │
│  │  AFTER INSERT OR UPDATE ON attendance                   │   │
│  │  FOR EACH ROW                                           │   │
│  │  EXECUTE FUNCTION notify_attendance_change();           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Schedule Triggers pou Lekòl

```
┌─────────────────────────────────────────────────────────────────┐
│              SCHEDULE TRIGGERS - LEKÒL                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  CHAK JOURS (8:00 AM):                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Cron: 0 8 * * 1-5                                      │   │
│  │  Aksyon: Voye rapèl prezans bay pwofesè                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  CHAK VANDREDI (3:00 PM):                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Cron: 0 15 * * 5                                       │   │
│  │  Aksyon: Voye rezime semèn bay paran                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  CHAK MWA (1ye jou, 9:00 AM):                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Cron: 0 9 1 * *                                        │   │
│  │  Aksyon: Jenere rapò mansyèl                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  CHAK SEMÈS (Janvye/Jen):                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Cron: 0 9 15 1,6 *                                     │   │
│  │  Aksyon: Jenere bilten                                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  REFERANS CRON:                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  *    *    *    *    *                                  │   │
│  │  │    │    │    │    │                                  │   │
│  │  │    │    │    │    └── Jou semèn (0-6, 0=Dimanch)    │   │
│  │  │    │    │    └─────── Mwa (1-12)                    │   │
│  │  │    │    └──────────── Jou mwa (1-31)                │   │
│  │  │    └───────────────── Lè (0-23)                     │   │
│  │  └────────────────────── Minit (0-59)                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 11.5 Rezime Chapit

### Pwen Kle yo

```
┌─────────────────────────────────────────────────────────────────┐
│                      REZIME CHAPIT 11                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ✓ LOJIK KONDISYONÈL                                           │
│    • IF Node pou desizyon binè                                 │
│    • Switch Node pou miltip opsyon                             │
│    • Expressions pou kondisyon dinamik                         │
│                                                                 │
│  ✓ LOOP AK ITERASYON                                           │
│    • Split In Batches pou gwo volim                            │
│    • Item Lists pou trete chak eleman                          │
│    • Code Node pou lojik konplèks                              │
│                                                                 │
│  ✓ JESYON ERÈ                                                  │
│    • Error Trigger pou kaptire erè                             │
│    • Logging nan databaz                                       │
│    • Retry logic ak exponential backoff                        │
│    • Alèt admin sou erè                                        │
│                                                                 │
│  ✓ WEBHOOK AK TRIGGER                                          │
│    • Supabase Database Webhooks                                │
│    • Schedule (Cron) pou orè                                   │
│    • HTTP Webhooks pou events ekstèn                           │
│                                                                 │
│  ✓ USE CASE: SISTÈM LEKÒL                                      │
│    • Alèt prezans kondisyonèl                                 │
│    • Rapò mansyèl otomatik                                    │
│    • Error logging ak alèt                                    │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  📚 CHAPIT PWOCHEN: Entegrasyon n8n ak AI                      │
└─────────────────────────────────────────────────────────────────┘
```

### Egzèsis Pratik

1. **Egzèsis 1**: Kreye IF kondisyon pou voye diferan mesaj selon mwayèn elèv
2. **Egzèsis 2**: Mete batch processing pou voye email bay 100 paran
3. **Egzèsis 3**: Ajoute error handling ak logging nan yon workflow egzistan
4. **Egzèsis 4**: Konfigire 3 schedule trigger pou tach lekòl diferan

---

*Pwochen Chapit: Entegrasyon n8n ak AI - OpenAI, Claude, ak Otomatizasyon Entèlijan*
