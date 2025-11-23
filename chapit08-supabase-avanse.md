# Kominote TWOKECRYPTO
# Chapit 8: Supabase Avanse

## 8.1 Row Level Security (RLS)

Row Level Security (RLS) se yon fonksyonalite PostgreSQL ki pèmèt ou kontwole aksè nan done nan nivo chak ranje.

### Konsèp RLS

```
┌─────────────────────────────────────────────────────────────────┐
│                 ROW LEVEL SECURITY (RLS)                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  SAN RLS:                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  User A ────▶ SELECT * FROM students                    │   │
│  │                    │                                     │   │
│  │                    ▼                                     │   │
│  │  ┌──────┬──────┬──────┬──────┬──────┐                   │   │
│  │  │ ID 1 │ ID 2 │ ID 3 │ ID 4 │ ID 5 │  Tout done!      │   │
│  │  └──────┴──────┴──────┴──────┴──────┘                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  AK RLS:                                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Parent A ────▶ SELECT * FROM students                  │   │
│  │      │               │                                   │   │
│  │      │               ▼                                   │   │
│  │      │    ┌─────────────────────────┐                   │   │
│  │      └───▶│  RLS Policy Check       │                   │   │
│  │           │  "parent_id = auth.uid" │                   │   │
│  │           └───────────┬─────────────┘                   │   │
│  │                       │                                  │   │
│  │                       ▼                                  │   │
│  │               ┌──────┬──────┐                           │   │
│  │               │ ID 1 │ ID 3 │  Sèlman pitit ou!        │   │
│  │               └──────┴──────┘                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### RLS pou Sistèm Lekòl

```sql
-- Aktive RLS sou tout tab
ALTER TABLE students ENABLE ROW LEVEL SECURITY;
ALTER TABLE teachers ENABLE ROW LEVEL SECURITY;
ALTER TABLE classes ENABLE ROW LEVEL SECURITY;
ALTER TABLE grades ENABLE ROW LEVEL SECURITY;
ALTER TABLE attendance ENABLE ROW LEVEL SECURITY;
ALTER TABLE parents ENABLE ROW LEVEL SECURITY;
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- Fonksyon pou jwenn wòl itilizatè
CREATE OR REPLACE FUNCTION get_user_role()
RETURNS TEXT AS $$
  SELECT role FROM profiles WHERE id = auth.uid()
$$ LANGUAGE sql SECURITY DEFINER;

-- Fonksyon pou jwenn parent_id
CREATE OR REPLACE FUNCTION get_parent_id()
RETURNS UUID AS $$
  SELECT parent_id FROM profiles WHERE id = auth.uid()
$$ LANGUAGE sql SECURITY DEFINER;

-- Fonksyon pou jwenn teacher_id
CREATE OR REPLACE FUNCTION get_teacher_id()
RETURNS UUID AS $$
  SELECT teacher_id FROM profiles WHERE id = auth.uid()
$$ LANGUAGE sql SECURITY DEFINER;
```

### Policy pou Tab Students

```sql
-- ADMIN: Aksè total
CREATE POLICY "Admins can do everything on students"
ON students FOR ALL
TO authenticated
USING (get_user_role() = 'admin')
WITH CHECK (get_user_role() = 'admin');

-- TEACHER: Wè elèv nan klas yo
CREATE POLICY "Teachers can view students in their classes"
ON students FOR SELECT
TO authenticated
USING (
  get_user_role() = 'teacher'
  AND class_id IN (
    SELECT id FROM classes WHERE teacher_id = get_teacher_id()
  )
);

-- PARENT: Wè pitit yo sèlman
CREATE POLICY "Parents can view their own children"
ON students FOR SELECT
TO authenticated
USING (
  get_user_role() = 'parent'
  AND parent_id = get_parent_id()
);
```

### Policy pou Tab Grades

```sql
-- ADMIN: Aksè total
CREATE POLICY "Admins full access to grades"
ON grades FOR ALL
TO authenticated
USING (get_user_role() = 'admin')
WITH CHECK (get_user_role() = 'admin');

-- TEACHER: Kreye ak modifye nòt pou elèv yo
CREATE POLICY "Teachers can manage grades for their students"
ON grades FOR ALL
TO authenticated
USING (
  get_user_role() = 'teacher'
  AND student_id IN (
    SELECT s.id FROM students s
    JOIN classes c ON s.class_id = c.id
    WHERE c.teacher_id = get_teacher_id()
  )
)
WITH CHECK (
  get_user_role() = 'teacher'
  AND teacher_id = get_teacher_id()
);

-- PARENT: Wè nòt pitit yo
CREATE POLICY "Parents can view their children grades"
ON grades FOR SELECT
TO authenticated
USING (
  get_user_role() = 'parent'
  AND student_id IN (
    SELECT id FROM students WHERE parent_id = get_parent_id()
  )
);
```

### Matris Aksè Konplè

```
┌─────────────────────────────────────────────────────────────────┐
│                    MATRIS AKSÈ RLS                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TAB          │ ADMIN      │ TEACHER    │ PARENT               │
│  ─────────────┼────────────┼────────────┼──────────────────────│
│  students     │ CRUD ALL   │ R (klas)   │ R (pitit)            │
│  teachers     │ CRUD ALL   │ R (self)   │ R (pwof pitit)       │
│  classes      │ CRUD ALL   │ R (own)    │ R (pitit)            │
│  grades       │ CRUD ALL   │ CRUD (klas)│ R (pitit)            │
│  attendance   │ CRUD ALL   │ CRUD (klas)│ R (pitit)            │
│  parents      │ CRUD ALL   │ R (klas)   │ RU (self)            │
│  profiles     │ CRUD ALL   │ RU (self)  │ RU (self)            │
│                                                                 │
│  Lejand: C=Create, R=Read, U=Update, D=Delete                  │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8.2 Edge Functions

Edge Functions se fonksyon serverless ki kouri sou kote itilizatè a pou pèfòmans optimal.

### Achitekti Edge Functions

```
┌─────────────────────────────────────────────────────────────────┐
│                    EDGE FUNCTIONS                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Client App (Lovable)                                    │   │
│  │       │                                                  │   │
│  │       │  fetch('/functions/v1/send-report')             │   │
│  │       │                                                  │   │
│  └───────┼──────────────────────────────────────────────────┘   │
│          │                                                      │
│          ▼                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Supabase Edge (Deno Deploy)                │   │
│  │                                                          │   │
│  │  ┌────────────────────────────────────────────────────┐ │   │
│  │  │  export async function handler(req: Request) {     │ │   │
│  │  │    // Lojik biznis                                 │ │   │
│  │  │    const student = await getStudent(id)            │ │   │
│  │  │    const report = generateReport(student)          │ │   │
│  │  │    await sendEmail(parent.email, report)           │ │   │
│  │  │    return new Response(JSON.stringify({ ok: true }))│ │   │
│  │  │  }                                                  │ │   │
│  │  └────────────────────────────────────────────────────┘ │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│          │                                                      │
│          ▼                                                      │
│  ┌───────────────┐  ┌───────────────┐  ┌───────────────┐       │
│  │   Database    │  │  Email API    │  │  Other APIs   │       │
│  │  (Supabase)   │  │  (Resend)     │  │              │       │
│  └───────────────┘  └───────────────┘  └───────────────┘       │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Edge Function: Voye Rapò Elèv

```typescript
// supabase/functions/send-student-report/index.ts
import { serve } from "https://deno.land/std@0.168.0/http/server.ts"
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

const corsHeaders = {
  'Access-Control-Allow-Origin': '*',
  'Access-Control-Allow-Headers': 'authorization, x-client-info, apikey, content-type',
}

serve(async (req) => {
  // Handle CORS
  if (req.method === 'OPTIONS') {
    return new Response('ok', { headers: corsHeaders })
  }

  try {
    const supabase = createClient(
      Deno.env.get('SUPABASE_URL') ?? '',
      Deno.env.get('SUPABASE_SERVICE_ROLE_KEY') ?? ''
    )

    const { student_id } = await req.json()

    // Jwenn enfòmasyon elèv
    const { data: student, error: studentError } = await supabase
      .from('students')
      .select(`
        *,
        parent:parents(*),
        class:classes(*),
        grades(*)
      `)
      .eq('id', student_id)
      .single()

    if (studentError) throw studentError

    // Kalkile mwayèn
    const average = student.grades.reduce((sum, g) => sum + g.score, 0)
      / student.grades.length

    // Jenere rapò
    const report = {
      student_name: `${student.first_name} ${student.last_name}`,
      class_name: student.class.name,
      average: average.toFixed(2),
      grades: student.grades,
      generated_at: new Date().toISOString()
    }

    // Voye imèl (ak Resend oswa lòt sèvis)
    const emailResponse = await fetch('https://api.resend.com/emails', {
      method: 'POST',
      headers: {
        'Authorization': `Bearer ${Deno.env.get('RESEND_API_KEY')}`,
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        from: 'lekol@example.com',
        to: student.parent.email,
        subject: `Rapò ${student.first_name} - ${student.class.name}`,
        html: generateEmailHTML(report)
      })
    })

    return new Response(
      JSON.stringify({ success: true, report }),
      { headers: { ...corsHeaders, 'Content-Type': 'application/json' } }
    )

  } catch (error) {
    return new Response(
      JSON.stringify({ error: error.message }),
      { headers: { ...corsHeaders, 'Content-Type': 'application/json' }, status: 400 }
    )
  }
})

function generateEmailHTML(report) {
  return `
    <h1>Rapò Akademik</h1>
    <p><strong>Elèv:</strong> ${report.student_name}</p>
    <p><strong>Klas:</strong> ${report.class_name}</p>
    <p><strong>Mwayèn:</strong> ${report.average}</p>
    <h2>Nòt pa Matyè</h2>
    <ul>
      ${report.grades.map(g => `<li>${g.subject}: ${g.score}</li>`).join('')}
    </ul>
  `
}
```

### Edge Function: Kalkile Estatistik Klas

```typescript
// supabase/functions/class-statistics/index.ts
import { serve } from "https://deno.land/std@0.168.0/http/server.ts"
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2'

serve(async (req) => {
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL') ?? '',
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY') ?? ''
  )

  const { class_id } = await req.json()

  // Jwenn tout nòt klas la
  const { data: grades } = await supabase
    .from('grades')
    .select('*, student:students!inner(class_id)')
    .eq('student.class_id', class_id)

  // Jwenn prezans
  const { data: attendance } = await supabase
    .from('attendance')
    .select('*, student:students!inner(class_id)')
    .eq('student.class_id', class_id)

  // Kalkile estatistik
  const stats = {
    total_students: new Set(grades.map(g => g.student_id)).size,
    average_grade: (grades.reduce((s, g) => s + g.score, 0) / grades.length).toFixed(2),
    highest_grade: Math.max(...grades.map(g => g.score)),
    lowest_grade: Math.min(...grades.map(g => g.score)),
    attendance_rate: (
      attendance.filter(a => a.status === 'present').length /
      attendance.length * 100
    ).toFixed(1),
    grades_by_subject: groupBy(grades, 'subject')
  }

  return new Response(JSON.stringify(stats))
})

function groupBy(arr, key) {
  return arr.reduce((acc, item) => {
    const group = item[key]
    if (!acc[group]) acc[group] = []
    acc[group].push(item)
    return acc
  }, {})
}
```

---

## 8.3 Storage ak Fichye

### Estrikti Storage pou Lekòl

```
┌─────────────────────────────────────────────────────────────────┐
│                    STORAGE STRUCTURE                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  📁 school-files (Bucket)                                      │
│  │                                                              │
│  ├── 📁 avatars/                                               │
│  │   ├── 📁 students/                                          │
│  │   │   ├── 🖼️ student-uuid-1.jpg                            │
│  │   │   └── 🖼️ student-uuid-2.jpg                            │
│  │   ├── 📁 teachers/                                          │
│  │   │   └── 🖼️ teacher-uuid-1.jpg                            │
│  │   └── 📁 parents/                                           │
│  │       └── 🖼️ parent-uuid-1.jpg                             │
│  │                                                              │
│  ├── 📁 documents/                                             │
│  │   ├── 📁 reports/                                           │
│  │   │   └── 📄 report-2024-q1.pdf                            │
│  │   ├── 📁 certificates/                                      │
│  │   │   └── 📄 cert-student-uuid.pdf                         │
│  │   └── 📁 homework/                                          │
│  │       └── 📁 class-uuid/                                    │
│  │           └── 📄 assignment-1.pdf                          │
│  │                                                              │
│  └── 📁 class-materials/                                       │
│      └── 📁 class-uuid/                                        │
│          ├── 📄 syllabus.pdf                                   │
│          └── 📄 lesson-1.pdf                                   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Konfigirasyon Storage

```sql
-- Kreye bucket
INSERT INTO storage.buckets (id, name, public)
VALUES ('school-files', 'school-files', false);

-- Policy pou avatars (piblik pou wè)
CREATE POLICY "Avatars are publicly accessible"
ON storage.objects FOR SELECT
USING (bucket_id = 'school-files' AND (storage.foldername(name))[1] = 'avatars');

-- Policy pou upload avatar (itilizatè otantifye)
CREATE POLICY "Users can upload their own avatar"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (
  bucket_id = 'school-files'
  AND (storage.foldername(name))[1] = 'avatars'
  AND (storage.foldername(name))[3] = auth.uid()::text
);

-- Policy pou dokiman (selon wòl)
CREATE POLICY "Teachers can upload class materials"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (
  bucket_id = 'school-files'
  AND (storage.foldername(name))[1] = 'class-materials'
  AND get_user_role() IN ('admin', 'teacher')
);

-- Policy pou li dokiman (elèv nan klas)
CREATE POLICY "Students can read their class materials"
ON storage.objects FOR SELECT
TO authenticated
USING (
  bucket_id = 'school-files'
  AND (storage.foldername(name))[1] = 'class-materials'
);
```

### Kòd pou Jesyon Fichye

```typescript
// lib/storage.ts
import { supabase } from './supabase'

export const storage = {
  // Upload avatar
  uploadAvatar: async (
    userId: string,
    userType: 'students' | 'teachers' | 'parents',
    file: File
  ) => {
    const fileExt = file.name.split('.').pop()
    const filePath = `avatars/${userType}/${userId}.${fileExt}`

    const { data, error } = await supabase.storage
      .from('school-files')
      .upload(filePath, file, { upsert: true })

    if (error) throw error

    // Jwenn URL piblik
    const { data: { publicUrl } } = supabase.storage
      .from('school-files')
      .getPublicUrl(filePath)

    return publicUrl
  },

  // Upload dokiman klas
  uploadClassDocument: async (
    classId: string,
    file: File,
    folder: 'homework' | 'materials' = 'materials'
  ) => {
    const filePath = `class-materials/${classId}/${folder}/${file.name}`

    const { data, error } = await supabase.storage
      .from('school-files')
      .upload(filePath, file)

    if (error) throw error
    return data.path
  },

  // Lis fichye nan yon folder
  listFiles: async (folder: string) => {
    const { data, error } = await supabase.storage
      .from('school-files')
      .list(folder)

    if (error) throw error
    return data
  },

  // Download fichye
  downloadFile: async (path: string) => {
    const { data, error } = await supabase.storage
      .from('school-files')
      .download(path)

    if (error) throw error
    return data
  },

  // Siprime fichye
  deleteFile: async (path: string) => {
    const { error } = await supabase.storage
      .from('school-files')
      .remove([path])

    if (error) throw error
    return true
  }
}
```

---

## 8.4 Realtime Subscriptions

### Achitekti Realtime

```
┌─────────────────────────────────────────────────────────────────┐
│                    REALTIME SUBSCRIPTIONS                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    PostgreSQL                            │   │
│  │                        │                                 │   │
│  │                        │ Change Event                    │   │
│  │                        ▼                                 │   │
│  │              ┌─────────────────┐                         │   │
│  │              │  Realtime Server│                         │   │
│  │              │  (WebSocket)    │                         │   │
│  │              └────────┬────────┘                         │   │
│  │                       │                                  │   │
│  │         ┌─────────────┼─────────────┐                   │   │
│  │         │             │             │                   │   │
│  │         ▼             ▼             ▼                   │   │
│  │    ┌─────────┐  ┌─────────┐   ┌─────────┐              │   │
│  │    │Client 1 │  │Client 2 │   │Client 3 │              │   │
│  │    │(Admin)  │  │(Teacher)│   │(Parent) │              │   │
│  │    └─────────┘  └─────────┘   └─────────┘              │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  EVENTS:                                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  INSERT  │  Nouvo ranje ajoute                          │   │
│  │  UPDATE  │  Ranje modifye                               │   │
│  │  DELETE  │  Ranje siprime                               │   │
│  │  *       │  Tout chanjman                               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Aktivasyon Realtime

```sql
-- Aktive realtime pou tab espesifik
ALTER PUBLICATION supabase_realtime ADD TABLE attendance;
ALTER PUBLICATION supabase_realtime ADD TABLE grades;
ALTER PUBLICATION supabase_realtime ADD TABLE students;
```

### Realtime nan Frontend

```typescript
// hooks/useRealtimeAttendance.ts
import { useEffect, useState } from 'react'
import { supabase } from '@/lib/supabase'
import { RealtimePostgresChangesPayload } from '@supabase/supabase-js'

type Attendance = {
  id: string
  student_id: string
  date: string
  status: 'present' | 'absent' | 'late' | 'excused'
}

export function useRealtimeAttendance(classId: string) {
  const [attendance, setAttendance] = useState<Attendance[]>([])
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    // Chaje done inisyal
    const fetchInitial = async () => {
      const { data } = await supabase
        .from('attendance')
        .select('*, student:students!inner(class_id)')
        .eq('student.class_id', classId)
        .eq('date', new Date().toISOString().split('T')[0])

      setAttendance(data || [])
      setLoading(false)
    }

    fetchInitial()

    // Subscribe pou chanjman realtime
    const channel = supabase
      .channel('attendance-changes')
      .on(
        'postgres_changes',
        {
          event: '*',
          schema: 'public',
          table: 'attendance'
        },
        (payload: RealtimePostgresChangesPayload<Attendance>) => {
          if (payload.eventType === 'INSERT') {
            setAttendance(prev => [...prev, payload.new])
          } else if (payload.eventType === 'UPDATE') {
            setAttendance(prev =>
              prev.map(a => a.id === payload.new.id ? payload.new : a)
            )
          } else if (payload.eventType === 'DELETE') {
            setAttendance(prev =>
              prev.filter(a => a.id !== payload.old.id)
            )
          }
        }
      )
      .subscribe()

    // Cleanup
    return () => {
      supabase.removeChannel(channel)
    }
  }, [classId])

  return { attendance, loading }
}
```

### Notifikasyon Realtime pou Paran

```typescript
// hooks/useParentNotifications.ts
import { useEffect } from 'react'
import { supabase } from '@/lib/supabase'
import { useToast } from '@/hooks/use-toast'

export function useParentNotifications(parentId: string) {
  const { toast } = useToast()

  useEffect(() => {
    // Subscribe pou nouvo nòt
    const gradesChannel = supabase
      .channel('parent-grades')
      .on(
        'postgres_changes',
        {
          event: 'INSERT',
          schema: 'public',
          table: 'grades',
          filter: `student_id=in.(SELECT id FROM students WHERE parent_id='${parentId}')`
        },
        async (payload) => {
          // Jwenn detay
          const { data: grade } = await supabase
            .from('grades')
            .select('*, student:students(first_name)')
            .eq('id', payload.new.id)
            .single()

          toast({
            title: 'Nouvo Nòt!',
            description: `${grade.student.first_name} resevwa ${grade.score} nan ${grade.subject}`
          })
        }
      )
      .subscribe()

    // Subscribe pou absans
    const attendanceChannel = supabase
      .channel('parent-attendance')
      .on(
        'postgres_changes',
        {
          event: 'INSERT',
          schema: 'public',
          table: 'attendance',
          filter: `status=eq.absent`
        },
        async (payload) => {
          // Verifye si se pitit paran an
          const { data: student } = await supabase
            .from('students')
            .select('first_name, parent_id')
            .eq('id', payload.new.student_id)
            .single()

          if (student?.parent_id === parentId) {
            toast({
              title: 'Notifikasyon Absans',
              description: `${student.first_name} make kòm absan jodi a`,
              variant: 'destructive'
            })
          }
        }
      )
      .subscribe()

    return () => {
      supabase.removeChannel(gradesChannel)
      supabase.removeChannel(attendanceChannel)
    }
  }, [parentId, toast])
}
```

---

## 8.5 Rezime Chapit

### Pwen Kle yo

```
┌─────────────────────────────────────────────────────────────────┐
│                      REZIME CHAPIT 8                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ✓ ROW LEVEL SECURITY (RLS)                                    │
│    • Kontwòl aksè nan nivo ranje                               │
│    • Policy pa wòl (admin, teacher, parent)                    │
│    • Fonksyon helper (get_user_role, get_parent_id)            │
│                                                                 │
│  ✓ EDGE FUNCTIONS                                              │
│    • Serverless functions nan Deno                             │
│    • Lojik biznis konplèks                                     │
│    • Entegrasyon API ekstèn (email, etc.)                     │
│                                                                 │
│  ✓ STORAGE                                                     │
│    • Avatars, dokiman, materyèl klas                          │
│    • Policy sekirize pa wòl                                   │
│    • Upload/Download/Delete operations                         │
│                                                                 │
│  ✓ REALTIME                                                    │
│    • WebSocket subscriptions                                   │
│    • Notifikasyon enstantane                                  │
│    • INSERT/UPDATE/DELETE events                               │
│                                                                 │
│  ✓ USE CASE: SISTÈM LEKÒL                                      │
│    • RLS pou pwoteje done elèv                                │
│    • Edge function pou rapò                                   │
│    • Realtime pou prezans ak nòt                              │
│    • Storage pou dokiman                                      │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  📚 CHAPIT PWOCHEN: Entegre Lovable ak Supabase               │
└─────────────────────────────────────────────────────────────────┘
```

### Egzèsis Pratik

1. **Egzèsis 1**: Mete RLS policies pou tab attendance
2. **Egzèsis 2**: Kreye yon Edge Function pou kalkile mwayèn yon elèv
3. **Egzèsis 3**: Konfigire Storage pou upload foto elèv
4. **Egzèsis 4**: Mete realtime subscription pou nouvo nòt

---

*Pwochen Chapit: Entegre Lovable ak Supabase - Konekte Frontend ak Backend*
