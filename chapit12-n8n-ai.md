# Kominote TWOKECRYPTO
# Chapit 12: Entegrasyon n8n ak AI

## 12.1 Konekte ak OpenAI/Claude

### Achitekti AI Integration

```
┌─────────────────────────────────────────────────────────────────┐
│                 N8N + AI INTEGRATION                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │  ┌─────────┐    ┌─────────┐    ┌─────────┐             │   │
│  │  │ Trigger │───▶│Prepare  │───▶│   AI    │             │   │
│  │  │         │    │ Prompt  │    │  Node   │             │   │
│  │  └─────────┘    └─────────┘    └────┬────┘             │   │
│  │                                      │                  │   │
│  │                        ┌─────────────┴─────────────┐    │   │
│  │                        │                           │    │   │
│  │                        ▼                           ▼    │   │
│  │                  ┌──────────┐               ┌──────────┐│   │
│  │                  │  OpenAI  │               │  Claude  ││   │
│  │                  │ GPT-4    │               │ Anthropic││   │
│  │                  └────┬─────┘               └────┬─────┘│   │
│  │                       │                          │      │   │
│  │                       └────────────┬─────────────┘      │   │
│  │                                    │                    │   │
│  │                                    ▼                    │   │
│  │                             ┌─────────────┐             │   │
│  │                             │  Process    │             │   │
│  │                             │  Response   │             │   │
│  │                             └─────────────┘             │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  USE CASES POU LEKÒL:                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Jenere feedback pèsonalize sou devwa                 │   │
│  │  • Rezime otomatik rapò                                 │   │
│  │  • Tradui dokiman nan plizyè lang                      │   │
│  │  • Analize santiman nan feedback paran                 │   │
│  │  • Kreye kesyon egzamen                                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Konfigirasyon Credentials

```
┌─────────────────────────────────────────────────────────────────┐
│              KONFIGIRE AI CREDENTIALS                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  OPENAI:                                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Ale nan n8n > Credentials > New                      │   │
│  │  2. Chwazi "OpenAI API"                                  │   │
│  │  3. Antre API Key: sk-xxxxxxxxxxxx                      │   │
│  │  4. Save                                                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ANTHROPIC (Claude):                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  1. Ale nan n8n > Credentials > New                      │   │
│  │  2. Chwazi "Anthropic API"                              │   │
│  │  3. Antre API Key: sk-ant-xxxxxxxxxxxx                  │   │
│  │  4. Save                                                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  MODÈL DISPONIB:                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  OpenAI:                                                 │   │
│  │  • gpt-4-turbo (pi avanse, pi chè)                      │   │
│  │  • gpt-4 (avanse)                                       │   │
│  │  • gpt-3.5-turbo (rapid, mwens chè)                     │   │
│  │                                                          │   │
│  │  Anthropic:                                              │   │
│  │  • claude-3-opus (pi avanse)                            │   │
│  │  • claude-3-sonnet (balanse)                            │   │
│  │  • claude-3-haiku (rapid, mwens chè)                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 12.2 Otomatize Kontni

### Workflow: Jenere Feedback Elèv

```
┌─────────────────────────────────────────────────────────────────┐
│         WORKFLOW: AI FEEDBACK SOU NÒT                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SENARYO:                                                      │
│  Lè yon pwofesè antre nòt, AI jenere feedback pèsonalize       │
│  pou elèv la ak konsèy pou amelyorasyon.                       │
│                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│  │Supabase │───▶│Get Full │───▶│ Build   │───▶│  OpenAI │     │
│  │ Trigger │    │ Context │    │ Prompt  │    │ GPT-4   │     │
│  │(grades) │    │         │    │         │    │         │     │
│  └─────────┘    └─────────┘    └─────────┘    └────┬────┘     │
│                                                     │          │
│                       ┌─────────────────────────────┘          │
│                       │                                         │
│                       ▼                                         │
│                 ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│                 │ Parse   │───▶│  Save   │───▶│  Send   │     │
│                 │Response │    │Feedback │    │ Email   │     │
│                 └─────────┘    └─────────┘    └─────────┘     │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Prompt pou Feedback

```javascript
// Code Node: Build AI Prompt
const student = $input.item.json;
const grade = student.grade;
const subject = grade.subject;
const score = grade.score;
const historicalGrades = student.grades.filter(g => g.subject === subject);

const prompt = `
Ou se yon pwofesè ekspè nan ${subject} nan yon lekòl ayisyen.

ELÈV: ${student.first_name} ${student.last_name}
MATYÈ: ${subject}
NÒT AKTYÈL: ${score}/100
ISTWA NÒT: ${historicalGrades.map(g => g.score).join(', ')}

Ekri yon feedback pèsonalize ki:
1. Rekonèt efò elèv la (2-3 fraz)
2. Idantifye pwen fò (2-3 pwen)
3. Sijere amelyorasyon espesifik (2-3 sijèsyon)
4. Bay yon mo ankourajman

Ekri an Kreyòl Ayisyen. Kenbe yon ton ankourajan men reyalis.
Limit: 200 mo.
`;

return {
  json: {
    ...student,
    ai_prompt: prompt
  }
};
```

### OpenAI Node Configuration

```json
{
  "node": "OpenAI",
  "parameters": {
    "resource": "chat",
    "model": "gpt-4-turbo",
    "messages": {
      "values": [
        {
          "role": "system",
          "content": "Ou se yon asistan edikasyon ayisyen ki ede elèv yo pwogreze."
        },
        {
          "role": "user",
          "content": "={{ $json.ai_prompt }}"
        }
      ]
    },
    "options": {
      "temperature": 0.7,
      "maxTokens": 500
    }
  }
}
```

### Save Feedback

```javascript
// Code Node: Process & Save Feedback
const input = $input.item.json;
const aiResponse = input.message.content;

// Save nan Supabase
return {
  json: {
    student_id: input.student_id,
    grade_id: input.grade.id,
    feedback_text: aiResponse,
    generated_at: new Date().toISOString(),
    model_used: 'gpt-4-turbo'
  }
};
```

---

## 12.3 Workflow Entèlijan

### AI-Powered Attendance Analysis

```
┌─────────────────────────────────────────────────────────────────┐
│         WORKFLOW: ANALIZ PREZANS ENTÈLIJAN                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SENARYO:                                                      │
│  Analize pattern prezans ak AI pou idantifye elèv              │
│  ki bezwen atansyon espesyal.                                  │
│                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│  │Schedule │───▶│Get 30-Day│───▶│ Group   │───▶│   AI    │     │
│  │ Weekly  │    │Attendance│    │by Student│    │Analysis │     │
│  └─────────┘    └─────────┘    └─────────┘    └────┬────┘     │
│                                                     │          │
│                       ┌─────────────────────────────┘          │
│                       │                                         │
│                       ▼                                         │
│                 ┌─────────┐                                    │
│                 │  Parse  │                                    │
│                 │Findings │                                    │
│                 └────┬────┘                                    │
│                      │                                         │
│         ┌────────────┴────────────┐                           │
│         │                         │                           │
│    risk_level=high          risk_level=medium                 │
│         │                         │                           │
│         ▼                         ▼                           │
│   ┌─────────┐               ┌─────────┐                       │
│   │ Alert   │               │ Monitor │                       │
│   │Counselor│               │  List   │                       │
│   │& Parent │               │         │                       │
│   └─────────┘               └─────────┘                       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### AI Analysis Prompt

```javascript
// Code Node: Build Analysis Prompt
const studentsData = $input.all();

const analysisPrompt = `
Ou se yon analis edikasyon ekspè. Analize done prezans sa yo
pou idantifye elèv ki ka bezwen entèvansyon.

DONE PREZANS (30 dènye jou):
${JSON.stringify(studentsData.map(s => ({
  non: s.json.student_name,
  jou_prezan: s.json.present_days,
  jou_absan: s.json.absent_days,
  jou_an_reta: s.json.late_days,
  pattern: s.json.absence_pattern // "consecutive", "sporadic", "monday_heavy"
})), null, 2)}

Pou chak elèv, bay:
1. risk_level: "high", "medium", "low"
2. concern_type: "chronic_absence", "pattern_concern", "improving", "stable"
3. recommendation: Aksyon espesifik (1-2 fraz)
4. priority_score: 1-10

Retounen repons nan fòma JSON.
`;

return { json: { prompt: analysisPrompt } };
```

### Parse AI Response

```javascript
// Code Node: Parse AI Analysis
const aiResponse = $input.item.json.message.content;

// Parse JSON from AI response
let analysis;
try {
  // Extract JSON from response
  const jsonMatch = aiResponse.match(/\[[\s\S]*\]/);
  analysis = JSON.parse(jsonMatch[0]);
} catch (e) {
  // Fallback parsing
  analysis = [];
}

// Return individual items for each student
return analysis.map(student => ({
  json: {
    student_name: student.non,
    risk_level: student.risk_level,
    concern_type: student.concern_type,
    recommendation: student.recommendation,
    priority_score: student.priority_score,
    analyzed_at: new Date().toISOString()
  }
}));
```

---

## 12.4 Pwosesis Done Otonòm

### Workflow: Klasifikasyon Feedback Paran

```
┌─────────────────────────────────────────────────────────────────┐
│         WORKFLOW: ANALIZE FEEDBACK PARAN                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SENARYO:                                                      │
│  Klasifye feedback paran otomatikman pa kategori               │
│  ak santiman, epi route nan depatman apwopriye.                │
│                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐                    │
│  │ Webhook │───▶│   AI    │───▶│ Switch  │                    │
│  │(Feedback│    │Classify │    │Category │                    │
│  │  Form)  │    │         │    │         │                    │
│  └─────────┘    └─────────┘    └────┬────┘                    │
│                                      │                         │
│       ┌──────────┬──────────┬───────┴───────┬──────────┐      │
│       │          │          │               │          │      │
│  academic   discipline  transport    facilities    other     │
│       │          │          │               │          │      │
│       ▼          ▼          ▼               ▼          ▼      │
│  ┌────────┐ ┌────────┐ ┌────────┐    ┌────────┐ ┌────────┐  │
│  │Academic│ │Discipline│ │Transport│  │Facilities│ │General│  │
│  │ Dept   │ │  Dept   │ │  Dept   │    │  Dept   │ │ Admin │  │
│  └────────┘ └────────┘ └────────┘    └────────┘ └────────┘  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Classification Prompt

```javascript
// Classification AI Prompt
const feedback = $input.item.json;

const classifyPrompt = `
Klasifye feedback paran sa a:

FEEDBACK:
"${feedback.message}"

PARAN: ${feedback.parent_name}
ELÈV: ${feedback.student_name}
KLAS: ${feedback.class_name}

Retounen JSON ak:
{
  "category": "academic" | "discipline" | "transport" | "facilities" | "other",
  "sentiment": "positive" | "neutral" | "negative",
  "urgency": "high" | "medium" | "low",
  "summary": "Rezime nan 1-2 fraz",
  "suggested_action": "Aksyon rekòmande",
  "keywords": ["mo kle 1", "mo kle 2"]
}
`;

return { json: { ...feedback, classify_prompt: classifyPrompt } };
```

### Full Automation Pipeline

```
┌─────────────────────────────────────────────────────────────────┐
│         PIPELINE OTOMATIZASYON KONPLÈ                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. KOLÈK DONE                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Nòt nouvo → Trigger                                  │   │
│  │  • Prezans → Trigger                                    │   │
│  │  • Feedback form → Webhook                              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  2. ANALIZE AK AI                                              │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Jenere feedback pèsonalize                           │   │
│  │  • Idantifye pattern ak risk                            │   │
│  │  • Klasifye ak kategorize                               │   │
│  │  • Predi pèfòmans                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  3. AKSYON OTOMATIK                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Voye notifikasyon siblé                             │   │
│  │  • Kreye tach pou staff                                │   │
│  │  • Planifye rankontre                                  │   │
│  │  • Update rapò                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  4. RAPÒ AK DASHBOARD                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Rezime AI chak semèn                                 │   │
│  │  • Trend analysis                                       │   │
│  │  • Rekòmandasyon aksyon                                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Weekly AI Summary Workflow

```javascript
// Code Node: Generate Weekly Summary Prompt
const weekData = $input.all();

const summaryPrompt = `
Ou se analis edikasyon prensipal pou Lekòl ABC.
Jenere yon rezime egzekitif pou semèn ki sot pase a.

DONE SEMÈN SA:

ELÈV:
- Total elèv: ${weekData[0].json.total_students}
- Mwayèn prezans: ${weekData[0].json.avg_attendance}%
- Elèv ak risk prezans: ${weekData[0].json.at_risk_count}

NÒT:
- Mwayèn global: ${weekData[1].json.avg_grade}
- Amelyorasyon: ${weekData[1].json.improving_count} elèv
- Bezwen sipò: ${weekData[1].json.struggling_count} elèv

FEEDBACK PARAN:
- Total resevwa: ${weekData[2].json.feedback_count}
- Santiman pozitif: ${weekData[2].json.positive_pct}%
- Sijè prensipal: ${weekData[2].json.top_topics.join(', ')}

ENSIDAN:
- Disiplin: ${weekData[3].json.discipline_incidents}
- Rezoud: ${weekData[3].json.resolved_count}

Bay:
1. Rezime egzekitif (3-4 fraz)
2. 3 siksè semèn nan
3. 3 defi pou adrese
4. 5 rekòmandasyon prioritè pou semèn kap vini

Ekri an Kreyòl Ayisyen, pwofesyonèl men aksesib.
`;

return { json: { summary_prompt: summaryPrompt } };
```

---

## 12.5 Rezime Chapit

### Pwen Kle yo

```
┌─────────────────────────────────────────────────────────────────┐
│                      REZIME CHAPIT 12                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ✓ AI INTEGRATION                                              │
│    • OpenAI (GPT-4) ak Anthropic (Claude)                     │
│    • Konfigirasyon credentials                                 │
│    • Chwazi bon modèl pou tach la                             │
│                                                                 │
│  ✓ KONTNI OTOMATIZE                                            │
│    • Feedback pèsonalize sou nòt                              │
│    • Prompt engineering pou edikasyon                         │
│    • Pwosesis response AI                                     │
│                                                                 │
│  ✓ WORKFLOW ENTÈLIJAN                                          │
│    • Analiz pattern prezans                                   │
│    • Risk assessment otomatik                                 │
│    • Routing entèlijan                                        │
│                                                                 │
│  ✓ DONE PROCESSING                                             │
│    • Klasifikasyon feedback                                   │
│    • Santiman analysis                                        │
│    • Weekly AI summaries                                      │
│                                                                 │
│  ✓ USE CASE: SISTÈM LEKÒL                                      │
│    • Feedback elèv AI-powered                                 │
│    • Analiz prezans prediksyonèl                             │
│    • Rapò egzekitif otomatik                                 │
│    • Klasifikasyon feedback paran                            │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  📚 PATI PWOCHEN: Entegrasyon Avanse ak Pwojè Final           │
└─────────────────────────────────────────────────────────────────┘
```

### Egzèsis Pratik

1. **Egzèsis 1**: Kreye workflow ki jenere feedback pèsonalize pou 5 elèv tès
2. **Egzèsis 2**: Mete klasifikasyon AI pou feedback fòm
3. **Egzèsis 3**: Kreye weekly summary workflow ak AI
4. **Egzèsis 4**: Konbine miltip AI analysis nan yon pipeline konplè

---

*Pati Pwochen: Entegrasyon Avanse - Konekte Lovable + Supabase + n8n*
