# Kominote TWOKECRYPTO
# Chapit 9: Entegre Lovable ak Supabase

## 9.1 Konekte Lovable ak Supabase

### Achitekti Entegrasyon

```
┌─────────────────────────────────────────────────────────────────┐
│            LOVABLE + SUPABASE INTEGRATION                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   LOVABLE (Frontend)                     │   │
│  │                                                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │   │
│  │  │   React  │  │ TanStack │  │  Supabase│              │   │
│  │  │Components│  │  Query   │  │  Client  │              │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘              │   │
│  │       │             │             │                     │   │
│  │       └─────────────┴─────────────┘                     │   │
│  │                     │                                    │   │
│  └─────────────────────┼────────────────────────────────────┘   │
│                        │                                        │
│                        │  HTTPS / WebSocket                     │
│                        │                                        │
│  ┌─────────────────────┼────────────────────────────────────┐   │
│  │                     ▼                                    │   │
│  │               SUPABASE (Backend)                         │   │
│  │                                                          │   │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐              │   │
│  │  │  REST    │  │   Auth   │  │ Realtime │              │   │
│  │  │   API    │  │  Server  │  │  Server  │              │   │
│  │  └────┬─────┘  └────┬─────┘  └────┬─────┘              │   │
│  │       │             │             │                     │   │
│  │       └─────────────┴─────────────┘                     │   │
│  │                     │                                    │   │
│  │                     ▼                                    │   │
│  │              ┌──────────────┐                            │   │
│  │              │  PostgreSQL  │                            │   │
│  │              │   Database   │                            │   │
│  │              └──────────────┘                            │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Etap Entegrasyon nan Lovable

```
┌─────────────────────────────────────────────────────────────────┐
│              ETAP POU KONEKTE LOVABLE AK SUPABASE              │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ETAP 1: Nan Lovable, klike sou ikòn Supabase                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  [⚡ Supabase] Connect                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  ETAP 2: Antre credentials                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Project URL: [https://xxx.supabase.co        ]         │   │
│  │  Anon Key:    [eyJhbGciOiJIUzI1...            ]         │   │
│  │                                                          │   │
│  │  [Connect to Supabase]                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  ETAP 3: Lovable jenere automatikman                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ✓ lib/supabase.ts - Client configuration               │   │
│  │  ✓ .env variables - VITE_SUPABASE_URL, ANON_KEY         │   │
│  │  ✓ Types generated - Database types from schema         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Konfigirasyon Supabase Client

```typescript
// lib/supabase.ts (jenere pa Lovable)
import { createClient } from '@supabase/supabase-js'
import type { Database } from '@/types/supabase'

const supabaseUrl = import.meta.env.VITE_SUPABASE_URL
const supabaseAnonKey = import.meta.env.VITE_SUPABASE_ANON_KEY

export const supabase = createClient<Database>(supabaseUrl, supabaseAnonKey)
```

### Types Jenere

```typescript
// types/supabase.ts
export type Database = {
  public: {
    Tables: {
      students: {
        Row: {
          id: string
          first_name: string
          last_name: string
          date_of_birth: string
          class_id: string | null
          parent_id: string | null
          status: string
          created_at: string
        }
        Insert: {
          id?: string
          first_name: string
          last_name: string
          date_of_birth: string
          class_id?: string | null
          parent_id?: string | null
          status?: string
          created_at?: string
        }
        Update: {
          id?: string
          first_name?: string
          last_name?: string
          date_of_birth?: string
          class_id?: string | null
          parent_id?: string | null
          status?: string
          created_at?: string
        }
      }
      // ... lòt tab
    }
  }
}
```

---

## 9.2 CRUD Operations

### Achitekti CRUD ak TanStack Query

```
┌─────────────────────────────────────────────────────────────────┐
│              CRUD OPERATIONS ARCHITECTURE                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    COMPONENT                             │   │
│  │                        │                                 │   │
│  │            ┌───────────┴───────────┐                    │   │
│  │            │                       │                    │   │
│  │            ▼                       ▼                    │   │
│  │      ┌──────────┐           ┌──────────┐               │   │
│  │      │ useQuery │           │useMutation│               │   │
│  │      │  (READ)  │           │(C/U/D)   │               │   │
│  │      └────┬─────┘           └────┬─────┘               │   │
│  │           │                      │                      │   │
│  │           └──────────┬───────────┘                      │   │
│  │                      │                                  │   │
│  │                      ▼                                  │   │
│  │              ┌──────────────┐                           │   │
│  │              │ Query Client │                           │   │
│  │              │    Cache     │                           │   │
│  │              └──────┬───────┘                           │   │
│  │                     │                                   │   │
│  └─────────────────────┼───────────────────────────────────┘   │
│                        │                                        │
│                        ▼                                        │
│              ┌──────────────────┐                              │
│              │  Supabase Client │                              │
│              └──────────────────┘                              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Hook pou CRUD Elèv

```typescript
// hooks/useStudents.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query'
import { supabase } from '@/lib/supabase'
import type { Database } from '@/types/supabase'

type Student = Database['public']['Tables']['students']['Row']
type StudentInsert = Database['public']['Tables']['students']['Insert']
type StudentUpdate = Database['public']['Tables']['students']['Update']

// READ - Jwenn tout elèv
export function useStudents(classId?: string) {
  return useQuery({
    queryKey: ['students', classId],
    queryFn: async () => {
      let query = supabase
        .from('students')
        .select(`
          *,
          class:classes(name, grade_level),
          parent:parents(first_name, last_name, email, phone)
        `)
        .order('last_name')

      if (classId) {
        query = query.eq('class_id', classId)
      }

      const { data, error } = await query
      if (error) throw error
      return data
    }
  })
}

// READ - Jwenn yon elèv
export function useStudent(id: string) {
  return useQuery({
    queryKey: ['students', id],
    queryFn: async () => {
      const { data, error } = await supabase
        .from('students')
        .select(`
          *,
          class:classes(*),
          parent:parents(*),
          grades(*),
          attendance(*)
        `)
        .eq('id', id)
        .single()

      if (error) throw error
      return data
    },
    enabled: !!id
  })
}

// CREATE
export function useCreateStudent() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: async (student: StudentInsert) => {
      const { data, error } = await supabase
        .from('students')
        .insert(student)
        .select()
        .single()

      if (error) throw error
      return data
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['students'] })
    }
  })
}

// UPDATE
export function useUpdateStudent() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: async ({ id, ...updates }: StudentUpdate & { id: string }) => {
      const { data, error } = await supabase
        .from('students')
        .update(updates)
        .eq('id', id)
        .select()
        .single()

      if (error) throw error
      return data
    },
    onSuccess: (data) => {
      queryClient.invalidateQueries({ queryKey: ['students'] })
      queryClient.invalidateQueries({ queryKey: ['students', data.id] })
    }
  })
}

// DELETE
export function useDeleteStudent() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: async (id: string) => {
      const { error } = await supabase
        .from('students')
        .delete()
        .eq('id', id)

      if (error) throw error
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['students'] })
    }
  })
}
```

### Konpozan Lis Elèv

```typescript
// components/StudentList.tsx
import { useStudents, useDeleteStudent } from '@/hooks/useStudents'
import { Button } from '@/components/ui/button'
import { Card, CardContent, CardHeader, CardTitle } from '@/components/ui/card'
import { Trash2, Edit, Eye } from 'lucide-react'
import { useNavigate } from 'react-router-dom'

export function StudentList({ classId }: { classId?: string }) {
  const { data: students, isLoading, error } = useStudents(classId)
  const deleteStudent = useDeleteStudent()
  const navigate = useNavigate()

  if (isLoading) {
    return <div className="animate-pulse">Chajman...</div>
  }

  if (error) {
    return <div className="text-red-500">Erè: {error.message}</div>
  }

  return (
    <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-3">
      {students?.map((student) => (
        <Card key={student.id}>
          <CardHeader>
            <CardTitle className="flex items-center justify-between">
              <span>{student.first_name} {student.last_name}</span>
              <span className="text-sm font-normal text-muted-foreground">
                {student.class?.name}
              </span>
            </CardTitle>
          </CardHeader>
          <CardContent>
            <div className="space-y-2 text-sm">
              <p>
                <span className="font-medium">Paran:</span>{' '}
                {student.parent?.first_name} {student.parent?.last_name}
              </p>
              <p>
                <span className="font-medium">Telefòn:</span>{' '}
                {student.parent?.phone}
              </p>
            </div>
            <div className="mt-4 flex gap-2">
              <Button
                size="sm"
                variant="outline"
                onClick={() => navigate(`/students/${student.id}`)}
              >
                <Eye className="h-4 w-4" />
              </Button>
              <Button
                size="sm"
                variant="outline"
                onClick={() => navigate(`/students/${student.id}/edit`)}
              >
                <Edit className="h-4 w-4" />
              </Button>
              <Button
                size="sm"
                variant="destructive"
                onClick={() => deleteStudent.mutate(student.id)}
                disabled={deleteStudent.isPending}
              >
                <Trash2 className="h-4 w-4" />
              </Button>
            </div>
          </CardContent>
        </Card>
      ))}
    </div>
  )
}
```

### Fòm Kreye/Modifye Elèv

```typescript
// components/StudentForm.tsx
import { useForm } from 'react-hook-form'
import { useCreateStudent, useUpdateStudent, useStudent } from '@/hooks/useStudents'
import { useClasses } from '@/hooks/useClasses'
import { useParents } from '@/hooks/useParents'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from '@/components/ui/select'
import { useNavigate } from 'react-router-dom'
import { useToast } from '@/hooks/use-toast'

type StudentFormData = {
  first_name: string
  last_name: string
  date_of_birth: string
  class_id: string
  parent_id: string
}

export function StudentForm({ studentId }: { studentId?: string }) {
  const navigate = useNavigate()
  const { toast } = useToast()

  const { data: student } = useStudent(studentId || '')
  const { data: classes } = useClasses()
  const { data: parents } = useParents()

  const createStudent = useCreateStudent()
  const updateStudent = useUpdateStudent()

  const { register, handleSubmit, setValue, formState: { errors } } = useForm<StudentFormData>({
    defaultValues: student || {}
  })

  const onSubmit = async (data: StudentFormData) => {
    try {
      if (studentId) {
        await updateStudent.mutateAsync({ id: studentId, ...data })
        toast({ title: 'Siksè', description: 'Elèv modifye' })
      } else {
        await createStudent.mutateAsync(data)
        toast({ title: 'Siksè', description: 'Nouvo elèv ajoute' })
      }
      navigate('/students')
    } catch (error) {
      toast({
        title: 'Erè',
        description: error.message,
        variant: 'destructive'
      })
    }
  }

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4 max-w-md">
      <div className="grid grid-cols-2 gap-4">
        <div>
          <Label htmlFor="first_name">Prenon</Label>
          <Input
            id="first_name"
            {...register('first_name', { required: 'Prenon obligatwa' })}
          />
          {errors.first_name && (
            <p className="text-sm text-red-500">{errors.first_name.message}</p>
          )}
        </div>
        <div>
          <Label htmlFor="last_name">Non</Label>
          <Input
            id="last_name"
            {...register('last_name', { required: 'Non obligatwa' })}
          />
        </div>
      </div>

      <div>
        <Label htmlFor="date_of_birth">Dat Nesans</Label>
        <Input
          id="date_of_birth"
          type="date"
          {...register('date_of_birth', { required: true })}
        />
      </div>

      <div>
        <Label htmlFor="class_id">Klas</Label>
        <Select onValueChange={(v) => setValue('class_id', v)}>
          <SelectTrigger>
            <SelectValue placeholder="Chwazi yon klas" />
          </SelectTrigger>
          <SelectContent>
            {classes?.map((c) => (
              <SelectItem key={c.id} value={c.id}>
                {c.name} - {c.grade_level}e ane
              </SelectItem>
            ))}
          </SelectContent>
        </Select>
      </div>

      <div>
        <Label htmlFor="parent_id">Paran</Label>
        <Select onValueChange={(v) => setValue('parent_id', v)}>
          <SelectTrigger>
            <SelectValue placeholder="Chwazi paran" />
          </SelectTrigger>
          <SelectContent>
            {parents?.map((p) => (
              <SelectItem key={p.id} value={p.id}>
                {p.first_name} {p.last_name}
              </SelectItem>
            ))}
          </SelectContent>
        </Select>
      </div>

      <div className="flex gap-2">
        <Button type="submit" disabled={createStudent.isPending || updateStudent.isPending}>
          {studentId ? 'Modifye' : 'Kreye'} Elèv
        </Button>
        <Button type="button" variant="outline" onClick={() => navigate('/students')}>
          Anile
        </Button>
      </div>
    </form>
  )
}
```

---

## 9.3 Otantifikasyon nan Frontend

### AuthContext pou Lekòl

```typescript
// contexts/AuthContext.tsx
import { createContext, useContext, useEffect, useState } from 'react'
import { supabase } from '@/lib/supabase'
import type { User, Session } from '@supabase/supabase-js'

type Profile = {
  id: string
  role: 'admin' | 'teacher' | 'parent'
  first_name: string | null
  last_name: string | null
  teacher_id: string | null
  parent_id: string | null
}

type AuthContextType = {
  user: User | null
  profile: Profile | null
  session: Session | null
  loading: boolean
  signIn: (email: string, password: string) => Promise<void>
  signUp: (email: string, password: string, role: string) => Promise<void>
  signOut: () => Promise<void>
  isAdmin: boolean
  isTeacher: boolean
  isParent: boolean
}

const AuthContext = createContext<AuthContextType | undefined>(undefined)

export function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null)
  const [profile, setProfile] = useState<Profile | null>(null)
  const [session, setSession] = useState<Session | null>(null)
  const [loading, setLoading] = useState(true)

  useEffect(() => {
    // Jwenn sesyon inisyal
    supabase.auth.getSession().then(({ data: { session } }) => {
      setSession(session)
      setUser(session?.user ?? null)
      if (session?.user) {
        fetchProfile(session.user.id)
      }
      setLoading(false)
    })

    // Koute chanjman otantifikasyon
    const { data: { subscription } } = supabase.auth.onAuthStateChange(
      async (event, session) => {
        setSession(session)
        setUser(session?.user ?? null)

        if (session?.user) {
          await fetchProfile(session.user.id)
        } else {
          setProfile(null)
        }
      }
    )

    return () => subscription.unsubscribe()
  }, [])

  const fetchProfile = async (userId: string) => {
    const { data } = await supabase
      .from('profiles')
      .select('*')
      .eq('id', userId)
      .single()

    setProfile(data)
  }

  const signIn = async (email: string, password: string) => {
    const { error } = await supabase.auth.signInWithPassword({
      email,
      password
    })
    if (error) throw error
  }

  const signUp = async (email: string, password: string, role: string) => {
    const { error, data } = await supabase.auth.signUp({
      email,
      password
    })
    if (error) throw error

    // Mete wòl nan profil
    if (data.user) {
      await supabase
        .from('profiles')
        .update({ role })
        .eq('id', data.user.id)
    }
  }

  const signOut = async () => {
    const { error } = await supabase.auth.signOut()
    if (error) throw error
  }

  const value = {
    user,
    profile,
    session,
    loading,
    signIn,
    signUp,
    signOut,
    isAdmin: profile?.role === 'admin',
    isTeacher: profile?.role === 'teacher',
    isParent: profile?.role === 'parent'
  }

  return (
    <AuthContext.Provider value={value}>
      {children}
    </AuthContext.Provider>
  )
}

export const useAuth = () => {
  const context = useContext(AuthContext)
  if (context === undefined) {
    throw new Error('useAuth must be used within an AuthProvider')
  }
  return context
}
```

### Protected Route

```typescript
// components/ProtectedRoute.tsx
import { Navigate, Outlet } from 'react-router-dom'
import { useAuth } from '@/contexts/AuthContext'

type ProtectedRouteProps = {
  allowedRoles?: ('admin' | 'teacher' | 'parent')[]
}

export function ProtectedRoute({ allowedRoles }: ProtectedRouteProps) {
  const { user, profile, loading } = useAuth()

  if (loading) {
    return (
      <div className="flex h-screen items-center justify-center">
        <div className="animate-spin h-8 w-8 border-4 border-primary border-t-transparent rounded-full" />
      </div>
    )
  }

  if (!user) {
    return <Navigate to="/login" replace />
  }

  if (allowedRoles && profile && !allowedRoles.includes(profile.role)) {
    return <Navigate to="/unauthorized" replace />
  }

  return <Outlet />
}
```

### Login Page

```typescript
// pages/Login.tsx
import { useState } from 'react'
import { useNavigate } from 'react-router-dom'
import { useAuth } from '@/contexts/AuthContext'
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Label } from '@/components/ui/label'
import { Card, CardContent, CardDescription, CardHeader, CardTitle } from '@/components/ui/card'
import { useToast } from '@/hooks/use-toast'

export default function Login() {
  const [email, setEmail] = useState('')
  const [password, setPassword] = useState('')
  const [loading, setLoading] = useState(false)
  const { signIn } = useAuth()
  const navigate = useNavigate()
  const { toast } = useToast()

  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault()
    setLoading(true)

    try {
      await signIn(email, password)
      navigate('/dashboard')
    } catch (error) {
      toast({
        title: 'Erè Koneksyon',
        description: error.message,
        variant: 'destructive'
      })
    } finally {
      setLoading(false)
    }
  }

  return (
    <div className="min-h-screen flex items-center justify-center bg-gray-50">
      <Card className="w-full max-w-md">
        <CardHeader className="text-center">
          <CardTitle className="text-2xl">🏫 Sistèm Lekòl</CardTitle>
          <CardDescription>Konekte nan kont ou</CardDescription>
        </CardHeader>
        <CardContent>
          <form onSubmit={handleSubmit} className="space-y-4">
            <div>
              <Label htmlFor="email">Imèl</Label>
              <Input
                id="email"
                type="email"
                value={email}
                onChange={(e) => setEmail(e.target.value)}
                placeholder="ou@example.com"
                required
              />
            </div>
            <div>
              <Label htmlFor="password">Modpas</Label>
              <Input
                id="password"
                type="password"
                value={password}
                onChange={(e) => setPassword(e.target.value)}
                required
              />
            </div>
            <Button type="submit" className="w-full" disabled={loading}>
              {loading ? 'Koneksyon...' : 'Konekte'}
            </Button>
          </form>
        </CardContent>
      </Card>
    </div>
  )
}
```

---

## 9.4 Optimize Requèt yo

### Teknik Optimizasyon

```
┌─────────────────────────────────────────────────────────────────┐
│                 OPTIMIZASYON REQUÈT                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. SELECT ESPESIFIK (pa SELECT *)                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ❌ select('*')                                          │   │
│  │  ✅ select('id, first_name, last_name, class_id')       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  2. PAGINATION                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  .range(0, 9)     // Premye 10 rezilta                  │   │
│  │  .range(10, 19)   // Pwochen 10                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  3. FILTRE NAN SÈVÈ (pa nan client)                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ❌ data.filter(s => s.status === 'active')             │   │
│  │  ✅ .eq('status', 'active')                             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  4. INDEX DATABASE                                             │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  CREATE INDEX idx_students_class ON students(class_id); │   │
│  │  CREATE INDEX idx_grades_student ON grades(student_id); │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  5. CACHING AK TANSTACK QUERY                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  staleTime: 5 * 60 * 1000  // 5 minit                   │   │
│  │  cacheTime: 30 * 60 * 1000 // 30 minit                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Hook Optimize pou Pagination

```typescript
// hooks/useStudentsPaginated.ts
import { useQuery } from '@tanstack/react-query'
import { supabase } from '@/lib/supabase'
import { useState } from 'react'

const PAGE_SIZE = 10

export function useStudentsPaginated(classId?: string) {
  const [page, setPage] = useState(0)

  const query = useQuery({
    queryKey: ['students', 'paginated', classId, page],
    queryFn: async () => {
      const from = page * PAGE_SIZE
      const to = from + PAGE_SIZE - 1

      let q = supabase
        .from('students')
        .select('id, first_name, last_name, status, class:classes(name)',
          { count: 'exact' })
        .order('last_name')
        .range(from, to)

      if (classId) {
        q = q.eq('class_id', classId)
      }

      const { data, error, count } = await q
      if (error) throw error

      return {
        students: data,
        totalCount: count ?? 0,
        totalPages: Math.ceil((count ?? 0) / PAGE_SIZE)
      }
    },
    staleTime: 5 * 60 * 1000, // 5 minit
    placeholderData: (previousData) => previousData
  })

  return {
    ...query,
    page,
    setPage,
    nextPage: () => setPage(p => p + 1),
    prevPage: () => setPage(p => Math.max(0, p - 1)),
    hasNextPage: query.data ? page < query.data.totalPages - 1 : false,
    hasPrevPage: page > 0
  }
}
```

### Konpozan Pagination

```typescript
// components/PaginatedStudentList.tsx
import { useStudentsPaginated } from '@/hooks/useStudentsPaginated'
import { Button } from '@/components/ui/button'
import { ChevronLeft, ChevronRight } from 'lucide-react'

export function PaginatedStudentList({ classId }: { classId?: string }) {
  const {
    data,
    isLoading,
    page,
    nextPage,
    prevPage,
    hasNextPage,
    hasPrevPage
  } = useStudentsPaginated(classId)

  if (isLoading) return <div>Chajman...</div>

  return (
    <div className="space-y-4">
      {/* Lis Elèv */}
      <div className="divide-y">
        {data?.students.map((student) => (
          <div key={student.id} className="py-3 flex justify-between">
            <span>{student.first_name} {student.last_name}</span>
            <span className="text-muted-foreground">{student.class?.name}</span>
          </div>
        ))}
      </div>

      {/* Kontwòl Pagination */}
      <div className="flex items-center justify-between">
        <p className="text-sm text-muted-foreground">
          Paj {page + 1} sou {data?.totalPages} ({data?.totalCount} elèv)
        </p>
        <div className="flex gap-2">
          <Button
            variant="outline"
            size="sm"
            onClick={prevPage}
            disabled={!hasPrevPage}
          >
            <ChevronLeft className="h-4 w-4" />
            Avan
          </Button>
          <Button
            variant="outline"
            size="sm"
            onClick={nextPage}
            disabled={!hasNextPage}
          >
            Apre
            <ChevronRight className="h-4 w-4" />
          </Button>
        </div>
      </div>
    </div>
  )
}
```

---

## 9.5 Rezime Chapit

### Pwen Kle yo

```
┌─────────────────────────────────────────────────────────────────┐
│                      REZIME CHAPIT 9                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ✓ KONEKSYON LOVABLE-SUPABASE                                  │
│    • Konfigirasyon yon klik nan Lovable                        │
│    • Client Supabase jenere otomatikman                        │
│    • Types TypeScript pou tab yo                               │
│                                                                 │
│  ✓ CRUD OPERATIONS                                             │
│    • TanStack Query pou jesyon done                            │
│    • useQuery pou READ                                         │
│    • useMutation pou CREATE/UPDATE/DELETE                      │
│    • Cache invalidation otomatik                               │
│                                                                 │
│  ✓ OTANTIFIKASYON                                              │
│    • AuthContext pou eta global                                │
│    • Wòl itilizatè (admin, teacher, parent)                   │
│    • ProtectedRoute pou wout sekirize                         │
│                                                                 │
│  ✓ OPTIMIZASYON                                                │
│    • Select espesifik kolonn                                   │
│    • Pagination server-side                                    │
│    • Index databaz                                             │
│    • Caching ak staleTime                                      │
│                                                                 │
│  ✓ USE CASE: SISTÈM LEKÒL                                      │
│    • CRUD konplè pou elèv                                     │
│    • Fòm ak validasyon                                        │
│    • Lis paginye                                              │
│    • Login ak wòl                                             │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  📚 PATI PWOCHEN: Otomatizasyon ak n8n                         │
└─────────────────────────────────────────────────────────────────┘
```

### Egzèsis Pratik

1. **Egzèsis 1**: Kreye CRUD hooks pou tab `teachers`
2. **Egzèsis 2**: Mete pagination pou lis nòt
3. **Egzèsis 3**: Ajoute filtre pa klas nan lis elèv
4. **Egzèsis 4**: Kreye dashboard diferan pa wòl itilizatè

---

*Pati Pwochen: Otomatizasyon ak n8n - Otomatize pwosesis lekòl la*
