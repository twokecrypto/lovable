# Kominote TWOKECRYPTO
# Chapit 7: Komanse ak Supabase

## 7.1 Kisa Supabase Ye?

Supabase se yon altènatif open-source Firebase ki bay tout sa ou bezwen pou yon backend modèn: databaz PostgreSQL, otantifikasyon, storage, ak plis ankò.

### Achitekti Supabase

```
┌─────────────────────────────────────────────────────────────────┐
│                    ACHITEKTI SUPABASE                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    SUPABASE CLOUD                        │   │
│  │                                                          │   │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐   │   │
│  │  │PostgreSQL│ │  Auth    │ │ Storage  │ │ Realtime │   │   │
│  │  │ Database │ │ Service  │ │ (Files)  │ │ Subscript│   │   │
│  │  └────┬─────┘ └────┬─────┘ └────┬─────┘ └────┬─────┘   │   │
│  │       │            │            │            │          │   │
│  │       └────────────┴────────────┴────────────┘          │   │
│  │                         │                                │   │
│  │                         ▼                                │   │
│  │              ┌─────────────────────┐                     │   │
│  │              │    REST API         │                     │   │
│  │              │   (PostgREST)       │                     │   │
│  │              └─────────────────────┘                     │   │
│  │                         │                                │   │
│  │                         ▼                                │   │
│  │              ┌─────────────────────┐                     │   │
│  │              │   Edge Functions    │                     │   │
│  │              │     (Deno)          │                     │   │
│  │              └─────────────────────┘                     │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                            │                                    │
│                            ▼                                    │
│                ┌─────────────────────┐                         │
│                │   Aplikasyon Ou     │                         │
│                │   (React/Lovable)   │                         │
│                └─────────────────────┘                         │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Konparezon Supabase vs Firebase

| Karakteristik | Supabase | Firebase |
|--------------|----------|----------|
| Databaz | PostgreSQL (SQL) | Firestore (NoSQL) |
| Open Source | ✓ Wi | ✗ Non |
| Self-host | ✓ Posib | ✗ Non |
| Relasyon | ✓ Konplè | Limite |
| Requèt | SQL natif | Propriyetè |
| Pri | Jenere | Mwayèn-Chè |

---

## 7.2 Kreye Pwojè Supabase

### Etap Kreyasyon

```
┌─────────────────────────────────────────────────────────────────┐
│              KREYE PWOJÈ SUPABASE                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ETAP 1: Ale sou supabase.com                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  [Start your project] ──▶ Sign in with GitHub           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  ETAP 2: New Project                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Organization:  [Personal ▼]                             │   │
│  │  Project name:  [lekol-management    ]                   │   │
│  │  Database pass: [*****************   ]                   │   │
│  │  Region:        [East US ▼]                              │   │
│  │                                                          │   │
│  │  [Create new project]                                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  ETAP 3: Tann Setup (2-3 minit)                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ████████████████████░░░░░░░  Setting up database...    │   │
│  │  ✓ Database created                                      │   │
│  │  ✓ API generated                                         │   │
│  │  ✓ Auth configured                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  ETAP 4: Jwenn Credentials                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Settings > API                                          │   │
│  │                                                          │   │
│  │  Project URL: https://xxx.supabase.co                    │   │
│  │  Anon Key:    eyJhbGci...                               │   │
│  │  Service Key: eyJhbGci... (SEKRÈ - pa pataje!)          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Dashboard Supabase

```
┌─────────────────────────────────────────────────────────────────────────┐
│  🔷 Supabase    [lekol-management ▼]                    [@user]        │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────────────────────────────────┐  │
│  │   NAVIGATION    │  │               KONTNI                        │  │
│  │                 │  │                                             │  │
│  │  📊 Home        │  │   ┌─────────────────────────────────────┐  │  │
│  │  📋 Table Editor│  │   │  Database Statistics                │  │  │
│  │  🔐 Auth        │  │   │                                     │  │  │
│  │  📁 Storage     │  │   │  Tables: 5    Rows: 1,234           │  │  │
│  │  ⚡ Edge Funcs  │  │   │  Storage: 45MB   API Calls: 10K     │  │  │
│  │  📡 Realtime    │  │   │                                     │  │  │
│  │  📝 SQL Editor  │  │   └─────────────────────────────────────┘  │  │
│  │  📈 Reports     │  │                                             │  │
│  │  ⚙️ Settings    │  │   ┌─────────────────────────────────────┐  │  │
│  │                 │  │   │  Quick Actions                      │  │  │
│  │                 │  │   │  [New Table] [New Function] [Docs]  │  │  │
│  │                 │  │   └─────────────────────────────────────┘  │  │
│  │                 │  │                                             │  │
│  └─────────────────┘  └─────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 7.3 Databaz PostgreSQL

### Estrikti Databaz pou Lekòl (Use Case)

```
┌─────────────────────────────────────────────────────────────────┐
│        SCHEMA DATABAZ - SISTÈM JESYON LEKÒL                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌───────────────┐       ┌───────────────┐                     │
│  │   students    │       │   teachers    │                     │
│  ├───────────────┤       ├───────────────┤                     │
│  │ id (PK)       │       │ id (PK)       │                     │
│  │ first_name    │       │ first_name    │                     │
│  │ last_name     │       │ last_name     │                     │
│  │ date_of_birth │       │ email         │                     │
│  │ class_id (FK) │───┐   │ phone         │                     │
│  │ parent_id(FK) │─┐ │   │ subject       │                     │
│  │ created_at    │ │ │   │ created_at    │                     │
│  └───────────────┘ │ │   └───────┬───────┘                     │
│                    │ │           │                              │
│  ┌───────────────┐ │ │   ┌───────┴───────┐                     │
│  │   parents     │◄┘ │   │   classes     │                     │
│  ├───────────────┤   │   ├───────────────┤                     │
│  │ id (PK)       │   │   │ id (PK)       │                     │
│  │ first_name    │   └──▶│ name          │                     │
│  │ last_name     │       │ grade_level   │                     │
│  │ email         │       │ teacher_id(FK)│◄────────────────┐   │
│  │ phone         │       │ academic_year │                 │   │
│  │ address       │       │ created_at    │                 │   │
│  └───────────────┘       └───────────────┘                 │   │
│                                                            │   │
│  ┌───────────────┐       ┌───────────────┐                │   │
│  │   grades      │       │   attendance  │                │   │
│  ├───────────────┤       ├───────────────┤                │   │
│  │ id (PK)       │       │ id (PK)       │                │   │
│  │ student_id(FK)│       │ student_id(FK)│                │   │
│  │ subject       │       │ date          │                │   │
│  │ score         │       │ status        │                │   │
│  │ semester      │       │ note          │                │   │
│  │ teacher_id(FK)├───────┴───────────────┘                │   │
│  │ created_at    │                                         │   │
│  └───────────────┴─────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Kreye Tab yo nan SQL

```sql
-- Kreye tab pou jesyon lekòl

-- Tab teachers (Pwofesè)
CREATE TABLE teachers (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20),
  subject VARCHAR(100),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Tab classes (Klas)
CREATE TABLE classes (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  grade_level INTEGER NOT NULL,
  teacher_id UUID REFERENCES teachers(id),
  academic_year VARCHAR(9) NOT NULL, -- Ex: "2024-2025"
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Tab parents (Paran)
CREATE TABLE parents (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL,
  phone VARCHAR(20) NOT NULL,
  address TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Tab students (Elèv)
CREATE TABLE students (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  first_name VARCHAR(100) NOT NULL,
  last_name VARCHAR(100) NOT NULL,
  date_of_birth DATE NOT NULL,
  class_id UUID REFERENCES classes(id),
  parent_id UUID REFERENCES parents(id),
  enrollment_date DATE DEFAULT CURRENT_DATE,
  status VARCHAR(20) DEFAULT 'active',
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Tab grades (Nòt)
CREATE TABLE grades (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  student_id UUID REFERENCES students(id) ON DELETE CASCADE,
  subject VARCHAR(100) NOT NULL,
  score DECIMAL(5,2) NOT NULL,
  max_score DECIMAL(5,2) DEFAULT 100,
  semester VARCHAR(20) NOT NULL,
  teacher_id UUID REFERENCES teachers(id),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Tab attendance (Prezans)
CREATE TABLE attendance (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  student_id UUID REFERENCES students(id) ON DELETE CASCADE,
  date DATE NOT NULL,
  status VARCHAR(20) NOT NULL, -- 'present', 'absent', 'late', 'excused'
  note TEXT,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  UNIQUE(student_id, date)
);
```

### Tip Done PostgreSQL

```
┌─────────────────────────────────────────────────────────────────┐
│                TIP DONE POSTGRESQL                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  TÈKS                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  VARCHAR(n)  - Tèks ak limit karaktè                    │   │
│  │  TEXT        - Tèks san limit                           │   │
│  │  CHAR(n)     - Tèks fiks                                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  NIMEWO                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  INTEGER     - Nimewo antye                             │   │
│  │  BIGINT      - Gwo nimewo antye                         │   │
│  │  DECIMAL(p,s)- Nimewo ak desimal                        │   │
│  │  FLOAT       - Nimewo flotant                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  DAT AK TAN                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  DATE        - Dat sèlman (2024-01-15)                  │   │
│  │  TIME        - Lè sèlman (14:30:00)                     │   │
│  │  TIMESTAMP   - Dat ak lè                                │   │
│  │  TIMESTAMPTZ - Dat, lè, ak timezone                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  LÒT                                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  UUID        - Idantifyan inik inivèsèl                 │   │
│  │  BOOLEAN     - Vre/Fo                                   │   │
│  │  JSONB       - Done JSON (rechèch rapid)                │   │
│  │  ARRAY       - Lis valè                                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 7.4 Otantifikasyon Itilizatè

### Achitekti Otantifikasyon Supabase

```
┌─────────────────────────────────────────────────────────────────┐
│              OTANTIFIKASYON SUPABASE                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   METÒD LOGIN                            │   │
│  │                                                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌─────────┐ │   │
│  │  │  Email/  │  │  Magic   │  │  OAuth   │  │  Phone  │ │   │
│  │  │ Password │  │   Link   │  │ (Social) │  │   OTP   │ │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬────┘ │   │
│  │       │             │             │             │       │   │
│  │       └─────────────┴──────┬──────┴─────────────┘       │   │
│  │                            │                             │   │
│  │                            ▼                             │   │
│  │              ┌─────────────────────────┐                 │   │
│  │              │    Supabase Auth        │                 │   │
│  │              │    (GoTrue Server)      │                 │   │
│  │              └───────────┬─────────────┘                 │   │
│  │                          │                               │   │
│  │                          ▼                               │   │
│  │              ┌─────────────────────────┐                 │   │
│  │              │   JWT Token + Session   │                 │   │
│  │              └───────────┬─────────────┘                 │   │
│  │                          │                               │   │
│  │        ┌─────────────────┼─────────────────┐             │   │
│  │        ▼                 ▼                 ▼             │   │
│  │   ┌─────────┐      ┌─────────┐       ┌─────────┐        │   │
│  │   │auth.users│      │RLS Check│       │ Client │        │   │
│  │   │  Table  │      │  (DB)   │       │  App   │        │   │
│  │   └─────────┘      └─────────┘       └─────────┘        │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Konfigirasyon Auth pou Lekòl

```
┌─────────────────────────────────────────────────────────────────┐
│         WÒLR ITILIZATÈ POU SISTÈM LEKÒL                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                          │   │
│  │  ADMIN                 TEACHER               PARENT      │   │
│  │  ┌─────────┐          ┌─────────┐          ┌─────────┐  │   │
│  │  │ ★★★★★   │          │ ★★★☆☆   │          │ ★☆☆☆☆   │  │   │
│  │  │ Full    │          │ Limited │          │ Read    │  │   │
│  │  │ Access  │          │ Write   │          │ Only    │  │   │
│  │  └─────────┘          └─────────┘          └─────────┘  │   │
│  │                                                          │   │
│  │  Aksyon:              Aksyon:              Aksyon:       │   │
│  │  • CRUD tout tab      • Nòt elèv yo        • Wè pitit   │   │
│  │  • Jesyon users       • Prezans            • Wè nòt     │   │
│  │  • Rapò               • Wè klas yo         • Wè prezans │   │
│  │  • Konfigirasyon      • Mesaj paran        • Mesaj prof │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Tab Profil Itilizatè

```sql
-- Tab profil pou etann auth.users
CREATE TABLE profiles (
  id UUID REFERENCES auth.users(id) ON DELETE CASCADE PRIMARY KEY,
  role VARCHAR(20) NOT NULL DEFAULT 'parent',
  first_name VARCHAR(100),
  last_name VARCHAR(100),
  avatar_url TEXT,
  phone VARCHAR(20),

  -- Referans espesifik pa wòl
  teacher_id UUID REFERENCES teachers(id),
  parent_id UUID REFERENCES parents(id),

  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),

  CONSTRAINT valid_role CHECK (role IN ('admin', 'teacher', 'parent'))
);

-- Trigger pou kreye profil otomatikman
CREATE OR REPLACE FUNCTION handle_new_user()
RETURNS TRIGGER AS $$
BEGIN
  INSERT INTO profiles (id, role)
  VALUES (NEW.id, 'parent');
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_auth_user_created
  AFTER INSERT ON auth.users
  FOR EACH ROW
  EXECUTE FUNCTION handle_new_user();
```

### Kòd Otantifikasyon

```typescript
// lib/supabase.ts
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY

export const supabase = createClient(supabaseUrl, supabaseAnonKey)

// Fonksyon otantifikasyon
export const auth = {
  // Enskripsyon
  signUp: async (email: string, password: string) => {
    const { data, error } = await supabase.auth.signUp({
      email,
      password,
    })
    return { data, error }
  },

  // Koneksyon
  signIn: async (email: string, password: string) => {
    const { data, error } = await supabase.auth.signInWithPassword({
      email,
      password,
    })
    return { data, error }
  },

  // Dekoneksyon
  signOut: async () => {
    const { error } = await supabase.auth.signOut()
    return { error }
  },

  // Jwenn sesyon aktyèl
  getSession: async () => {
    const { data: { session } } = await supabase.auth.getSession()
    return session
  },

  // Jwenn itilizatè aktyèl
  getUser: async () => {
    const { data: { user } } = await supabase.auth.getUser()
    return user
  }
}
```

---

## 7.5 Rezime Chapit

### Pwen Kle yo

```
┌─────────────────────────────────────────────────────────────────┐
│                      REZIME CHAPIT 7                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ✓ SUPABASE                                                    │
│    • Backend-as-a-Service open-source                          │
│    • PostgreSQL + Auth + Storage + Realtime                    │
│    • Altènatif Firebase ak SQL                                 │
│                                                                 │
│  ✓ KREYE PWOJÈ                                                 │
│    • Dashboard entuitif                                        │
│    • API credentials otomatik                                  │
│    • Setup rapid (2-3 minit)                                   │
│                                                                 │
│  ✓ DATABAZ                                                     │
│    • PostgreSQL konplè                                         │
│    • Relasyon ak Foreign Keys                                  │
│    • Tip done rich (UUID, JSONB, etc.)                        │
│                                                                 │
│  ✓ OTANTIFIKASYON                                              │
│    • Email/Password, Magic Link, OAuth                         │
│    • JWT tokens ak sessions                                    │
│    • Wòl itilizatè (admin, teacher, parent)                   │
│                                                                 │
│  ✓ USE CASE: SISTÈM LEKÒL                                      │
│    • Schema konplè pou jesyon lekòl                           │
│    • Tab: students, teachers, classes, grades, attendance      │
│    • Profil itilizatè ak wòl                                  │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  📚 CHAPIT PWOCHEN: Supabase Avanse - RLS, Edge Functions     │
└─────────────────────────────────────────────────────────────────┘
```

### Egzèsis Pratik

1. **Egzèsis 1**: Kreye yon pwojè Supabase pou lekòl pa ou
2. **Egzèsis 2**: Kreye tout tab yo selon schema a
3. **Egzèsis 3**: Ajoute 5 pwofesè, 3 klas, ak 10 elèv tès
4. **Egzèsis 4**: Teste otantifikasyon ak 3 kont diferan (admin, teacher, parent)

---

*Pwochen Chapit: Supabase Avanse - Row Level Security, Edge Functions, Storage*
