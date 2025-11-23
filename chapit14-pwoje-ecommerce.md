# Kominote TWOKECRYPTO
# Chapit 14: Pwojè Pratik - Sistèm Jesyon Lekòl Otonòm

## 14.1 Planifikasyon Pwojè a

### Vizyon Pwojè

```
┌─────────────────────────────────────────────────────────────────┐
│         SISTÈM JESYON LEKÒL OTONÒM - VIZYON                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  OBJEKTIF:                                                     │
│  Kreye yon sistèm jesyon lekòl konplè ki otomatize:            │
│  • Jesyon elèv, pwofesè, ak paran                             │
│  • Suivi prezans ak nòt                                       │
│  • Kominikasyon otomatik                                      │
│  • Rapò ak analiz AI                                          │
│                                                                 │
│  ITILIZATÈ:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │  ADMIN         PWOFESÈ         PARAN          ELÈV      │   │
│  │  ┌─────┐       ┌─────┐        ┌─────┐       ┌─────┐    │   │
│  │  │     │       │     │        │     │       │     │    │   │
│  │  │ 👔  │       │ 👩‍🏫 │        │ 👨‍👩‍👧 │       │ 🎓  │    │   │
│  │  │     │       │     │        │     │       │     │    │   │
│  │  └─────┘       └─────┘        └─────┘       └─────┘    │   │
│  │                                                          │   │
│  │  • Jesyon tout  • Antre nòt   • Wè rapò    • Wè nòt   │   │
│  │  • Rapò        • Prezans      • Notifikasyon• Devwa   │   │
│  │  • Config      • Mesaj paran  • Mesaj prof  • Orè     │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  FONKSYONALITE:                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ☑ Dashboard pa wòl                                     │   │
│  │  ☑ CRUD elèv, pwofesè, klas                            │   │
│  │  ☑ Antre ak suivi prezans                              │   │
│  │  ☑ Antre ak suivi nòt                                  │   │
│  │  ☑ Notifikasyon otomatik (email, SMS)                  │   │
│  │  ☑ Rapò mansyèl AI-generated                           │   │
│  │  ☑ Analiz risk ak alèt                                 │   │
│  │  ☑ Bilten otomatik                                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    PROJECT STRUCTURE                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  lekol-app/                                                    │
│  │                                                              │
│  ├── src/                                                      │
│  │   ├── components/                                           │
│  │   │   ├── ui/              # shadcn components              │
│  │   │   ├── layout/          # Header, Sidebar, Footer        │
│  │   │   ├── students/        # Student components             │
│  │   │   ├── teachers/        # Teacher components             │
│  │   │   ├── attendance/      # Attendance components          │
│  │   │   ├── grades/          # Grade components               │
│  │   │   └── reports/         # Report components              │
│  │   │                                                         │
│  │   ├── pages/                                                │
│  │   │   ├── auth/            # Login, Register                │
│  │   │   ├── dashboard/       # Role-based dashboards          │
│  │   │   ├── students/        # Student pages                  │
│  │   │   ├── attendance/      # Attendance pages               │
│  │   │   ├── grades/          # Grade pages                    │
│  │   │   └── reports/         # Report pages                   │
│  │   │                                                         │
│  │   ├── hooks/               # Custom hooks                   │
│  │   ├── contexts/            # React contexts                 │
│  │   ├── lib/                 # Utilities, Supabase client     │
│  │   └── types/               # TypeScript types               │
│  │                                                              │
│  ├── supabase/                                                 │
│  │   ├── migrations/          # Database migrations            │
│  │   └── functions/           # Edge functions                 │
│  │                                                              │
│  └── n8n/                                                      │
│      └── workflows/           # Exported workflow JSONs        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 14.2 Kreye Frontend ak Lovable

### Pwompt pou Dashboard Admin

```
Kreye yon dashboard admin pou sistèm jesyon lekòl ak:

LAYOUT:
- Sidebar navigasyon sou goch ak lyen: Dashboard, Elèv, Pwofesè,
  Klas, Prezans, Nòt, Rapò, Settings
- Header ak search, notifikasyon bell, ak avatar itilizatè
- Kontni prensipal ak breadcrumb

DASHBOARD WIDGETS:
1. 4 Statistik Cards:
   - Total Elèv (ak % chanjman)
   - Total Pwofesè
   - Prezans Jodi a (%)
   - Mwayèn Akademik

2. Graf liy: Prezans dènye 30 jou

3. Tab: 5 Dènye Aktivite
   - Elèv nouvo
   - Nòt ajoute
   - Absans

4. Lis: Elèv ki bezwen atansyon (mwayèn < 60 oswa prezans < 80%)

DESIGN:
- Dark mode pa defo
- Koulè prensipal: blue-600
- Koulè aksan: amber-500
- Font: Inter
- Animasyon subtil sou hover
```

### Pwompt pou Paj Elèv

```
Kreye paj jesyon elèv ak:

HEADER:
- Tit "Elèv" ak breadcrumb
- Bouton "+ Nouvo Elèv"
- Search bar ak filtre (klas, estati)

LIS ELÈV (Table):
- Kolonn: Foto, Non, Klas, Paran, Mwayèn, Prezans, Aksyon
- Pagination (10/25/50 pa paj)
- Sorting sou chak kolonn
- Checkbox pou seleksyon miltip
- Aksyon: View, Edit, Delete

MODAL KREYE/MODIFYE:
- Form ak fields: Prenon, Non, Dat Nesans
- Select pou Klas
- Select pou Paran (ak opsyon kreye nouvo)
- Avatar upload
- Validasyon fòm

DETAIL VIEW (Drawer ou Modal):
- Foto ak non
- Enfòmasyon jeneral
- Tabs: Nòt, Prezans, Dokiman
- Graf pèfòmans
```

### Pwompt pou Prezans

```
Kreye sistèm antre prezans ak:

VIEW CHWAZI KLAS:
- Grid ou List de tout klas
- Klik sou klas pou wè elèv

VIEW ANTRE PREZANS:
- Header: Non klas, Dat (date picker), Pwofesè
- Lis elèv ak foto tou pre non
- Pou chak elèv: 4 bouton radio
  - ✅ Prezan
  - ❌ Absan
  - ⏰ An Reta
  - 📝 Eskize
- Input pou nòt (opsyonèl)
- Bouton "Save Tout" nan ba a

DASHBOARD PREZANS:
- Estatistik jodi a pa klas
- Graf prezans semèn nan
- Lis elèv absan jodi a ak notifikasyon status
```

### Konpozan Reusable

```typescript
// components/students/StudentCard.tsx
import { Avatar, AvatarFallback, AvatarImage } from "@/components/ui/avatar"
import { Badge } from "@/components/ui/badge"
import { Card, CardContent } from "@/components/ui/card"

interface StudentCardProps {
  student: {
    id: string
    first_name: string
    last_name: string
    avatar_url?: string
    class_name: string
    average_grade: number
    attendance_rate: number
  }
  onClick?: () => void
}

export function StudentCard({ student, onClick }: StudentCardProps) {
  const initials = `${student.first_name[0]}${student.last_name[0]}`

  const getStatusColor = () => {
    if (student.average_grade < 60 || student.attendance_rate < 80) {
      return "destructive"
    }
    if (student.average_grade >= 85 && student.attendance_rate >= 95) {
      return "success"
    }
    return "secondary"
  }

  return (
    <Card
      className="cursor-pointer hover:shadow-lg transition-shadow"
      onClick={onClick}
    >
      <CardContent className="p-4">
        <div className="flex items-center gap-4">
          <Avatar className="h-12 w-12">
            <AvatarImage src={student.avatar_url} />
            <AvatarFallback>{initials}</AvatarFallback>
          </Avatar>

          <div className="flex-1">
            <h3 className="font-semibold">
              {student.first_name} {student.last_name}
            </h3>
            <p className="text-sm text-muted-foreground">
              {student.class_name}
            </p>
          </div>

          <div className="text-right">
            <Badge variant={getStatusColor()}>
              {student.average_grade.toFixed(1)}%
            </Badge>
            <p className="text-xs text-muted-foreground mt-1">
              Prezans: {student.attendance_rate}%
            </p>
          </div>
        </div>
      </CardContent>
    </Card>
  )
}
```

---

## 14.3 Backend ak Supabase

### Database Schema Konplè

```sql
-- ====================================
-- SISTÈM JESYON LEKÒL - DATABASE SCHEMA
-- ====================================

-- Enable necessary extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- ====================================
-- CORE TABLES
-- ====================================

-- Teachers table
CREATE TABLE teachers (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20),
  subject VARCHAR(100),
  hire_date DATE DEFAULT CURRENT_DATE,
  status VARCHAR(20) DEFAULT 'active',
  avatar_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Classes table
CREATE TABLE classes (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  grade_level INTEGER NOT NULL,
  teacher_id UUID REFERENCES teachers(id),
  academic_year VARCHAR(9) NOT NULL,
  capacity INTEGER DEFAULT 30,
  room_number VARCHAR(20),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Parents table
CREATE TABLE parents (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20) NOT NULL,
  phone_secondary VARCHAR(20),
  address TEXT,
  occupation VARCHAR(100),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Students table
CREATE TABLE students (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  date_of_birth DATE NOT NULL,
  gender VARCHAR(10),
  class_id UUID REFERENCES classes(id),
  parent_id UUID REFERENCES parents(id),
  enrollment_date DATE DEFAULT CURRENT_DATE,
  status VARCHAR(20) DEFAULT 'active',
  avatar_url TEXT,
  medical_notes TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Grades table
CREATE TABLE grades (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  student_id UUID REFERENCES students(id) ON DELETE CASCADE,
  subject VARCHAR(100) NOT NULL,
  assignment_name VARCHAR(200),
  score DECIMAL(5,2) NOT NULL,
  max_score DECIMAL(5,2) DEFAULT 100,
  grade_type VARCHAR(50) DEFAULT 'assignment', -- 'exam', 'quiz', 'homework'
  semester VARCHAR(20) NOT NULL,
  teacher_id UUID REFERENCES teachers(id),
  comments TEXT,
  ai_feedback TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Attendance table
CREATE TABLE attendance (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  student_id UUID REFERENCES students(id) ON DELETE CASCADE,
  class_id UUID REFERENCES classes(id),
  date DATE NOT NULL,
  status VARCHAR(20) NOT NULL CHECK (status IN ('present', 'absent', 'late', 'excused')),
  check_in_time TIME,
  note TEXT,
  recorded_by UUID REFERENCES teachers(id),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(student_id, date)
);

-- User Profiles table (extends auth.users)
CREATE TABLE profiles (
  id UUID REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
  role VARCHAR(20) NOT NULL DEFAULT 'parent' CHECK (role IN ('admin', 'teacher', 'parent')),
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  avatar_url TEXT,
  phone VARCHAR(20),
  teacher_id UUID REFERENCES teachers(id),
  parent_id UUID REFERENCES parents(id),
  preferences JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Notifications table
CREATE TABLE notifications (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  title VARCHAR(200) NOT NULL,
  message TEXT NOT NULL,
  type VARCHAR(50) NOT NULL, -- 'grade', 'attendance', 'announcement', 'alert'
  read BOOLEAN DEFAULT FALSE,
  metadata JSONB DEFAULT '{}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- AI Feedback table
CREATE TABLE ai_feedback (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  student_id UUID REFERENCES students(id) ON DELETE CASCADE,
  grade_id UUID REFERENCES grades(id),
  feedback_text TEXT NOT NULL,
  model_used VARCHAR(50),
  prompt_used TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- System Logs table
CREATE TABLE system_logs (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  source VARCHAR(50) NOT NULL,
  level VARCHAR(20) NOT NULL,
  message TEXT NOT NULL,
  metadata JSONB DEFAULT '{}',
  user_id UUID REFERENCES auth.users(id),
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- ====================================
-- INDEXES
-- ====================================

CREATE INDEX idx_students_class ON students(class_id);
CREATE INDEX idx_students_parent ON students(parent_id);
CREATE INDEX idx_grades_student ON grades(student_id);
CREATE INDEX idx_grades_teacher ON grades(teacher_id);
CREATE INDEX idx_attendance_student ON attendance(student_id);
CREATE INDEX idx_attendance_date ON attendance(date);
CREATE INDEX idx_notifications_user ON notifications(user_id);
CREATE INDEX idx_notifications_read ON notifications(read);

-- ====================================
-- ROW LEVEL SECURITY
-- ====================================

ALTER TABLE students ENABLE ROW LEVEL SECURITY;
ALTER TABLE teachers ENABLE ROW LEVEL SECURITY;
ALTER TABLE classes ENABLE ROW LEVEL SECURITY;
ALTER TABLE grades ENABLE ROW LEVEL SECURITY;
ALTER TABLE attendance ENABLE ROW LEVEL SECURITY;
ALTER TABLE parents ENABLE ROW LEVEL SECURITY;
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE notifications ENABLE ROW LEVEL SECURITY;

-- Helper function
CREATE OR REPLACE FUNCTION get_user_role()
RETURNS TEXT AS $$
  SELECT role FROM profiles WHERE id = auth.uid()
$$ LANGUAGE sql SECURITY DEFINER;

-- Students policies
CREATE POLICY "Admins full access to students" ON students
  FOR ALL TO authenticated
  USING (get_user_role() = 'admin')
  WITH CHECK (get_user_role() = 'admin');

CREATE POLICY "Teachers view class students" ON students
  FOR SELECT TO authenticated
  USING (
    get_user_role() = 'teacher' AND
    class_id IN (SELECT id FROM classes WHERE teacher_id = (
      SELECT teacher_id FROM profiles WHERE id = auth.uid()
    ))
  );

CREATE POLICY "Parents view own children" ON students
  FOR SELECT TO authenticated
  USING (
    get_user_role() = 'parent' AND
    parent_id = (SELECT parent_id FROM profiles WHERE id = auth.uid())
  );

-- ====================================
-- TRIGGERS
-- ====================================

-- Update timestamp trigger
CREATE OR REPLACE FUNCTION update_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_students_updated_at
  BEFORE UPDATE ON students
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

CREATE TRIGGER update_profiles_updated_at
  BEFORE UPDATE ON profiles
  FOR EACH ROW EXECUTE FUNCTION update_updated_at();

-- Create profile on user signup
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO profiles (id, role, first_name, last_name)
  VALUES (
    NEW.id,
    COALESCE(NEW.raw_user_meta_data->>'role', 'parent'),
    NEW.raw_user_meta_data->>'first_name',
    NEW.raw_user_meta_data->>'last_name'
  );
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW EXECUTE FUNCTION handle_new_user();
```

### Views pou Dashboard

```sql
-- View pou estatistik klas
CREATE OR REPLACE VIEW class_statistics AS
SELECT
  c.id AS class_id,
  c.name AS class_name,
  c.grade_level,
  t.first_name || ' ' || t.last_name AS teacher_name,
  COUNT(DISTINCT s.id) AS student_count,
  ROUND(AVG(g.score), 2) AS average_grade,
  ROUND(
    COUNT(CASE WHEN a.status = 'present' THEN 1 END)::DECIMAL /
    NULLIF(COUNT(a.id), 0) * 100, 1
  ) AS attendance_rate
FROM classes c
LEFT JOIN teachers t ON c.teacher_id = t.id
LEFT JOIN students s ON s.class_id = c.id
LEFT JOIN grades g ON g.student_id = s.id
LEFT JOIN attendance a ON a.student_id = s.id
GROUP BY c.id, c.name, c.grade_level, t.first_name, t.last_name;

-- View pou elèv ki bezwen atansyon
CREATE OR REPLACE VIEW students_at_risk AS
SELECT
  s.id,
  s.first_name,
  s.last_name,
  c.name AS class_name,
  ROUND(AVG(g.score), 2) AS average_grade,
  ROUND(
    COUNT(CASE WHEN a.status = 'present' THEN 1 END)::DECIMAL /
    NULLIF(COUNT(a.id), 0) * 100, 1
  ) AS attendance_rate,
  CASE
    WHEN AVG(g.score) < 60 AND
         COUNT(CASE WHEN a.status = 'present' THEN 1 END)::DECIMAL /
         NULLIF(COUNT(a.id), 0) * 100 < 80 THEN 'critical'
    WHEN AVG(g.score) < 60 THEN 'academic'
    WHEN COUNT(CASE WHEN a.status = 'present' THEN 1 END)::DECIMAL /
         NULLIF(COUNT(a.id), 0) * 100 < 80 THEN 'attendance'
    ELSE 'none'
  END AS risk_type
FROM students s
LEFT JOIN classes c ON s.class_id = c.id
LEFT JOIN grades g ON g.student_id = s.id
LEFT JOIN attendance a ON a.student_id = s.id
WHERE s.status = 'active'
GROUP BY s.id, s.first_name, s.last_name, c.name
HAVING
  AVG(g.score) < 60 OR
  COUNT(CASE WHEN a.status = 'present' THEN 1 END)::DECIMAL /
  NULLIF(COUNT(a.id), 0) * 100 < 80;
```

---

## 14.4 Otomatize ak n8n

### Workflow 1: Notifikasyon Prezans

```
┌─────────────────────────────────────────────────────────────────┐
│       N8N WORKFLOW: NOTIFIKASYON ABSANS                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│  │Supabase │───▶│   IF    │───▶│Get Parent│──▶│ Parallel│     │
│  │ Webhook │    │ Absent? │    │  Info   │    │  Send   │     │
│  │(attend) │    │         │    │         │    │         │     │
│  └─────────┘    └─────────┘    └─────────┘    └────┬────┘     │
│                                                     │          │
│                                          ┌──────────┼──────────┐
│                                          │          │          │
│                                          ▼          ▼          ▼
│                                       ┌─────┐   ┌─────┐   ┌─────┐
│                                       │Email│   │ SMS │   │Save │
│                                       │Send │   │Send │   │ Log │
│                                       └─────┘   └─────┘   └─────┘
│                                                                 │
│  TRIGGER: Supabase webhook on attendance INSERT                │
│  CONDITION: status = 'absent'                                  │
│  ACTIONS: Email + SMS to parent, Log notification              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Workflow 2: Rapò Mansyèl AI

```
┌─────────────────────────────────────────────────────────────────┐
│       N8N WORKFLOW: RAPÒ MANSYÈL                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│  │Schedule │───▶│Get All  │───▶│  Loop   │───▶│Calculate│     │
│  │ Monthly │    │Students │    │  Each   │    │  Stats  │     │
│  │(1st day)│    │         │    │         │    │         │     │
│  └─────────┘    └─────────┘    └─────────┘    └────┬────┘     │
│                                                     │          │
│                       ┌─────────────────────────────┘          │
│                       │                                         │
│                       ▼                                         │
│                 ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│                 │   AI    │───▶│Generate │───▶│  Send   │     │
│                 │Feedback │    │   PDF   │    │  Email  │     │
│                 │(OpenAI) │    │         │    │         │     │
│                 └─────────┘    └─────────┘    └─────────┘     │
│                                                                 │
│  SCHEDULE: Cron "0 9 1 * *" (1ye jou chak mwa, 9AM)           │
│  PROCESS: Loop through students, calculate, AI feedback        │
│  OUTPUT: PDF report emailed to parents                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Workflow 3: Alèt Risk

```
┌─────────────────────────────────────────────────────────────────┐
│       N8N WORKFLOW: ALÈT RISK                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────┐    ┌─────────┐    ┌─────────┐    ┌─────────┐     │
│  │Schedule │───▶│Query    │───▶│   AI    │───▶│ Switch  │     │
│  │ Daily   │    │At Risk  │    │ Analyze │    │Priority │     │
│  │ (6PM)   │    │ View    │    │         │    │         │     │
│  └─────────┘    └─────────┘    └─────────┘    └────┬────┘     │
│                                                     │          │
│                         ┌───────────────────────────┴──────────┐
│                         │                   │                  │
│                    critical              medium             low │
│                         │                   │                  │
│                         ▼                   ▼                  ▼
│                   ┌─────────┐         ┌─────────┐       ┌─────────┐
│                   │  Alert  │         │  Alert  │       │   Log   │
│                   │Admin+   │         │Counselor│       │  Only   │
│                   │Counselor│         │         │       │         │
│                   └─────────┘         └─────────┘       └─────────┘
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Workflow JSON Export

```json
{
  "name": "School - Absence Notification",
  "nodes": [
    {
      "name": "Webhook Trigger",
      "type": "n8n-nodes-base.webhook",
      "position": [250, 300],
      "parameters": {
        "path": "attendance-update",
        "httpMethod": "POST"
      }
    },
    {
      "name": "Check if Absent",
      "type": "n8n-nodes-base.if",
      "position": [450, 300],
      "parameters": {
        "conditions": {
          "string": [
            {
              "value1": "={{ $json.record.status }}",
              "operation": "equals",
              "value2": "absent"
            }
          ]
        }
      }
    },
    {
      "name": "Get Student & Parent",
      "type": "n8n-nodes-base.supabase",
      "position": [650, 200],
      "parameters": {
        "operation": "select",
        "table": "students",
        "filters": {
          "id": "={{ $json.record.student_id }}"
        },
        "returnAll": false,
        "limit": 1,
        "additionalFields": {
          "select": "*, parent:parents(*), class:classes(*)"
        }
      }
    },
    {
      "name": "Send Email",
      "type": "n8n-nodes-base.emailSend",
      "position": [850, 150],
      "parameters": {
        "toEmail": "={{ $json.parent.email }}",
        "subject": "Notifikasyon Absans - {{ $json.first_name }}",
        "text": "Bonjou,\n\nNou enfòme ou ke {{ $json.first_name }} {{ $json.last_name }} pa nan klas jodi a.\n\nSi ou gen kesyon, kontakte lekòl la.\n\nMèsi,\nLekòl ABC"
      }
    },
    {
      "name": "Send SMS",
      "type": "n8n-nodes-base.twilio",
      "position": [850, 300],
      "parameters": {
        "to": "={{ $json.parent.phone }}",
        "message": "Lekol ABC: {{ $json.first_name }} pa nan klas jodi a. Kontakte nou si ou gen kesyon."
      }
    }
  ],
  "connections": {
    "Webhook Trigger": {
      "main": [[{"node": "Check if Absent", "type": "main", "index": 0}]]
    },
    "Check if Absent": {
      "main": [[{"node": "Get Student & Parent", "type": "main", "index": 0}], []]
    },
    "Get Student & Parent": {
      "main": [[
        {"node": "Send Email", "type": "main", "index": 0},
        {"node": "Send SMS", "type": "main", "index": 0}
      ]]
    }
  }
}
```

---

## 14.5 Rezime Chapit

### Checklist Pwojè Konplè

```
┌─────────────────────────────────────────────────────────────────┐
│              CHECKLIST PWOJÈ LEKÒL                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  FRONTEND (Lovable)                                            │
│  ☐ Dashboard Admin ak widgets                                  │
│  ☐ Dashboard Pwofesè                                           │
│  ☐ Dashboard Paran                                             │
│  ☐ CRUD Elèv konplè                                           │
│  ☐ CRUD Pwofesè                                                │
│  ☐ CRUD Klas                                                   │
│  ☐ Sistèm antre prezans                                       │
│  ☐ Sistèm antre nòt                                           │
│  ☐ Paj rapò ak graf                                           │
│  ☐ Login/Register ak wòl                                      │
│  ☐ Responsive design                                           │
│                                                                 │
│  BACKEND (Supabase)                                            │
│  ☐ Database schema konplè                                      │
│  ☐ RLS policies pou tout tab                                  │
│  ☐ Views pou statistics                                        │
│  ☐ Triggers pou updated_at                                    │
│  ☐ Edge functions pou lojik konplèks                          │
│  ☐ Storage buckets pou fichye                                 │
│  ☐ Webhooks konfigire                                          │
│                                                                 │
│  AUTOMATION (n8n)                                              │
│  ☐ Workflow notifikasyon absans                               │
│  ☐ Workflow alèt nòt fèb                                      │
│  ☐ Workflow rapò mansyèl                                      │
│  ☐ Workflow alèt risk                                         │
│  ☐ Workflow rezime semèn                                      │
│  ☐ Error handling ak logging                                  │
│                                                                 │
│  TESTING & DEPLOYMENT                                          │
│  ☐ Teste tout fonksyonalite                                   │
│  ☐ Teste sekirite (RLS)                                       │
│  ☐ Teste workflow yo                                          │
│  ☐ Deploy Lovable                                              │
│  ☐ Deploy n8n (Docker)                                         │
│  ☐ Configure DNS & SSL                                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

*Pwochen Chapit: Scaling ak Pwodiksyon*
