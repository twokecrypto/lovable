# Kominote TWOKECRYPTO
# Chapit 5: Devlopman Avanse ak Lovable

## 5.1 Konpozan Konplèks

### Achitekti Konpozan

```
┌─────────────────────────────────────────────────────────────────┐
│                  YERACHI KONPOZAN REACT                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                       ┌─────────────┐                          │
│                       │    App      │                          │
│                       │  (Layout)   │                          │
│                       └──────┬──────┘                          │
│                              │                                  │
│           ┌──────────────────┼──────────────────┐              │
│           │                  │                  │              │
│           ▼                  ▼                  ▼              │
│    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐      │
│    │   Header    │    │    Main     │    │   Footer    │      │
│    │  Konpozan   │    │   Content   │    │  Konpozan   │      │
│    └──────┬──────┘    └──────┬──────┘    └─────────────┘      │
│           │                  │                                  │
│     ┌─────┴─────┐     ┌──────┴──────┐                          │
│     │           │     │             │                          │
│     ▼           ▼     ▼             ▼                          │
│  ┌──────┐  ┌──────┐  ┌──────┐  ┌──────┐                       │
│  │ Logo │  │ Nav  │  │ Card │  │ Form │                       │
│  └──────┘  └──────┘  └──────┘  └──────┘                       │
│                          │         │                           │
│                    ┌─────┴─┐   ┌───┴───┐                       │
│                    ▼       ▼   ▼       ▼                       │
│                ┌──────┐┌──────┐┌──────┐┌──────┐               │
│                │Image ││Button││Input ││Select│               │
│                └──────┘└──────┘└──────┘└──────┘               │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Konpozan Atomic Design

```
┌─────────────────────────────────────────────────────────────────┐
│                    ATOMIC DESIGN SYSTEM                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ATOMS (Eleman Debaz)                                          │
│  ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐ ┌─────┐                      │
│  │Button│ │Input│ │Label│ │Icon │ │Badge│                      │
│  └─────┘ └─────┘ └─────┘ └─────┘ └─────┘                      │
│      │       │       │       │       │                         │
│      └───────┴───────┴───────┴───────┘                         │
│                      │                                          │
│                      ▼                                          │
│  MOLECULES (Gwoup Atoms)                                       │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                       │
│  │SearchBar │ │ NavItem  │ │FormField │                       │
│  │[🔍][   ]│ │ [📄] Lyen│ │Label+Input│                       │
│  └──────────┘ └──────────┘ └──────────┘                       │
│       │            │             │                              │
│       └────────────┴─────────────┘                              │
│                    │                                            │
│                    ▼                                            │
│  ORGANISMS (Seksyon Konplè)                                    │
│  ┌────────────────────────────────────────┐                    │
│  │            Navigation Bar              │                    │
│  │  [Logo]  [Home] [About] [Contact]  [🔍]│                    │
│  └────────────────────────────────────────┘                    │
│                    │                                            │
│                    ▼                                            │
│  TEMPLATES (Layout Paj)                                        │
│  ┌────────────────────────────────────────┐                    │
│  │  [Header                            ]  │                    │
│  │  [Sidebar] [    Content Area       ]  │                    │
│  │  [Footer                            ]  │                    │
│  └────────────────────────────────────────┘                    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Pwompt pou Konpozan Konplèks

```
Kreye yon sistèm DataTable reitilizab ak fonksyonalite sa yo:

KONPOZAN PRENSIPAL:
- DataTable ki aksepte done dinamik
- Kolòn konfigirab ak sorting
- Pagination ak opsyon 10/25/50/100 pa paj
- Search bar pou filtè
- Checkbox pou seleksyon miltip
- Aksyon batch (siprime, ekspòte)

KOLONN SIPÒTE:
- Tèks senp
- Nimewo ak fòmataj
- Dat ak fòma lokal
- Badge pou estati
- Avatar ak non
- Aksyon (edit, delete, view)

PROPS:
- data: array objè
- columns: konfigirasyon kolonn
- onRowClick: callback
- selectable: boolean
- pagination: boolean

ESTIL:
- Tailwind CSS
- Hover state sou ranje
- Stripe altène pou lizibilite
- Responsive pou mobile (scroll horizontal)
```

---

## 5.2 Jesyon Eta ak State Management

### Tip Eta nan React

```
┌─────────────────────────────────────────────────────────────────┐
│                    TIP ETA NAN REACT                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    ETA LOKAL                             │   │
│  │  useState - Eta nan yon sèl konpozan                     │   │
│  │                                                          │   │
│  │  const [count, setCount] = useState(0)                   │   │
│  │  const [user, setUser] = useState(null)                  │   │
│  │  const [loading, setLoading] = useState(false)           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    ETA PATAJE                            │   │
│  │  Props Drilling - Pase eta atravè yerachi               │   │
│  │                                                          │   │
│  │  Parent ──[props]──▶ Child ──[props]──▶ GrandChild      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    ETA GLOBAL                            │   │
│  │  Context API / Zustand / Redux - Eta pou tout app       │   │
│  │                                                          │   │
│  │  ┌─────────────────────────────────────────────────┐    │   │
│  │  │              GLOBAL STATE                        │    │   │
│  │  │   user, theme, cart, notifications               │    │   │
│  │  └─────────────────────────────────────────────────┘    │   │
│  │           │         │         │          │              │   │
│  │           ▼         ▼         ▼          ▼              │   │
│  │        [Comp1]  [Comp2]   [Comp3]    [Comp4]            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                          │                                      │
│                          ▼                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    ETA SÈVÈ                              │   │
│  │  TanStack Query - Done ki soti nan API                  │   │
│  │                                                          │   │
│  │  const { data, isLoading } = useQuery({                 │   │
│  │    queryKey: ['users'],                                 │   │
│  │    queryFn: fetchUsers                                  │   │
│  │  })                                                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Flòt Done ak Context

```
┌─────────────────────────────────────────────────────────────────┐
│              CONTEXT API - FLÒT DONE GLOBAL                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  AuthContext.Provider                    │   │
│  │  ┌─────────────────────────────────────────────────┐    │   │
│  │  │  value = { user, login, logout, isAuthenticated} │    │   │
│  │  └─────────────────────────────────────────────────┘    │   │
│  │                         │                                │   │
│  │    ┌────────────────────┼────────────────────┐          │   │
│  │    │                    │                    │          │   │
│  │    ▼                    ▼                    ▼          │   │
│  │  ┌──────┐          ┌──────┐            ┌──────┐        │   │
│  │  │Navbar│          │ Page │            │Modal │        │   │
│  │  │      │          │      │            │      │        │   │
│  │  │useAuth│         │useAuth│           │useAuth│       │   │
│  │  └──────┘          └──────┘            └──────┘        │   │
│  │                                                          │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  KÒDK EGZANP:                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  // AuthContext.tsx                                      │   │
│  │  const AuthContext = createContext<AuthContextType>()    │   │
│  │                                                          │   │
│  │  export function AuthProvider({ children }) {            │   │
│  │    const [user, setUser] = useState(null)               │   │
│  │                                                          │   │
│  │    const login = async (email, password) => { ... }     │   │
│  │    const logout = () => setUser(null)                   │   │
│  │                                                          │   │
│  │    return (                                              │   │
│  │      <AuthContext.Provider value={{ user, login }}>     │   │
│  │        {children}                                        │   │
│  │      </AuthContext.Provider>                             │   │
│  │    )                                                     │   │
│  │  }                                                       │   │
│  │                                                          │   │
│  │  export const useAuth = () => useContext(AuthContext)   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Pwompt pou State Management

```
Mete an plas jesyon eta pou yon aplikasyon e-commerce:

CONTEXTS REQUIS:
1. AuthContext - Jesyon otantifikasyon
   - user (objè itilizatè oswa null)
   - isAuthenticated (boolean)
   - login(email, password)
   - logout()
   - register(userData)

2. CartContext - Jesyon pànye acha
   - items (array pwodui)
   - addItem(product, quantity)
   - removeItem(productId)
   - updateQuantity(productId, quantity)
   - clearCart()
   - total (kalkile otomatikman)

3. ThemeContext - Jesyon tema
   - theme ('light' | 'dark')
   - toggleTheme()

HOOKS PERSONNALIZE:
- useAuth() - aksè kontèks otantifikasyon
- useCart() - aksè kontèks pànye
- useTheme() - aksè kontèks tema

Mete tout kontèks yo nan yon fichye providers.tsx
```

---

## 5.3 Routing ak Navigasyon

### Achitekti Routing

```
┌─────────────────────────────────────────────────────────────────┐
│              REACT ROUTER - ACHITEKTI ROUTING                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    BrowserRouter                         │   │
│  │  ┌─────────────────────────────────────────────────┐    │   │
│  │  │                    Routes                        │    │   │
│  │  │                                                  │    │   │
│  │  │  /              →  <Home />                      │    │   │
│  │  │  /about         →  <About />                     │    │   │
│  │  │  /products      →  <Products />                  │    │   │
│  │  │  /products/:id  →  <ProductDetail />             │    │   │
│  │  │  /cart          →  <Cart />                      │    │   │
│  │  │  /checkout      →  <Checkout /> (protected)      │    │   │
│  │  │  /dashboard/*   →  <Dashboard /> (protected)     │    │   │
│  │  │  *              →  <NotFound />                  │    │   │
│  │  │                                                  │    │   │
│  │  └─────────────────────────────────────────────────┘    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Tip Wout yo

```
┌─────────────────────────────────────────────────────────────────┐
│                      TIP WOUT YO                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. WOUT ESTATIK                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  /about          →  Paj fikse                           │   │
│  │  /contact        →  Paj fikse                           │   │
│  │  /pricing        →  Paj fikse                           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  2. WOUT DINAMIK                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  /products/:id   →  id = paramèt dinamik                │   │
│  │  /users/:userId  →  userId = paramèt dinamik            │   │
│  │  /blog/:slug     →  slug = paramèt dinamik              │   │
│  │                                                          │   │
│  │  useParams() → { id: "123" }                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  3. WOUT NESTED                                                │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  /dashboard                                              │   │
│  │    ├── /dashboard/overview    →  Overview               │   │
│  │    ├── /dashboard/orders      →  Orders                 │   │
│  │    ├── /dashboard/products    →  Products               │   │
│  │    └── /dashboard/settings    →  Settings               │   │
│  │                                                          │   │
│  │  <Outlet /> → rann sou-wout nan layout                  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  4. WOUT PWOTEJE                                               │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  if (!isAuthenticated) {                                │   │
│  │    return <Navigate to="/login" />                      │   │
│  │  }                                                       │   │
│  │  return <Outlet />                                       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Layout ak Outlet

```
┌─────────────────────────────────────────────────────────────────┐
│                  LAYOUT AK OUTLET                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                   MainLayout                             │   │
│  │  ┌─────────────────────────────────────────────────┐    │   │
│  │  │  [           HEADER / NAVBAR           ]        │    │   │
│  │  ├─────────────────────────────────────────────────┤    │   │
│  │  │                                                  │    │   │
│  │  │                                                  │    │   │
│  │  │              <Outlet />                          │    │   │
│  │  │         (Kontni paj chanje)                      │    │   │
│  │  │                                                  │    │   │
│  │  │                                                  │    │   │
│  │  ├─────────────────────────────────────────────────┤    │   │
│  │  │  [              FOOTER                 ]        │    │   │
│  │  └─────────────────────────────────────────────────┘    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                  DashboardLayout                         │   │
│  │  ┌──────────┬──────────────────────────────────────┐    │   │
│  │  │          │  [      HEADER                  ]    │    │   │
│  │  │  SIDEBAR │──────────────────────────────────────│    │   │
│  │  │          │                                      │    │   │
│  │  │  [Home]  │         <Outlet />                   │    │   │
│  │  │  [Orders]│    (Kontni dashboard chanje)         │    │   │
│  │  │  [Users] │                                      │    │   │
│  │  │  [...]   │                                      │    │   │
│  │  │          │                                      │    │   │
│  │  └──────────┴──────────────────────────────────────┘    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Pwompt pou Routing

```
Konfigire sistèm routing konplè pou aplikasyon e-commerce:

LAYOUT:
1. MainLayout - Header, Outlet, Footer
2. DashboardLayout - Sidebar, Header, Outlet
3. AuthLayout - Layout senp san header/footer

WOUT PIBLIK:
- / (Home)
- /products (lis pwodui)
- /products/:id (detay pwodui)
- /categories/:slug (pwodui pa kategori)
- /about, /contact

WOUT OTANTIFIKASYON:
- /login (fòm login)
- /register (fòm enskripsyon)
- /forgot-password

WOUT PWOTEJE:
- /cart (pànye)
- /checkout (peman)
- /orders (istwa kòmand)
- /profile (pwofil itilizatè)

WOUT ADMIN (Dashboard):
- /dashboard (overview)
- /dashboard/products (jesyon pwodui)
- /dashboard/orders (jesyon kòmand)
- /dashboard/customers (jesyon kliyan)
- /dashboard/settings

Itilize ProtectedRoute pou wout ki mande otantifikasyon
ak AdminRoute pou wout admin sèlman
```

---

## 5.4 Estil ak Design System

### Tailwind CSS Classes Esansyèl

```
┌─────────────────────────────────────────────────────────────────┐
│              TAILWIND CSS - REFERANS RAPID                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  LAYOUT                           SPACING                       │
│  ┌────────────────────┐          ┌────────────────────┐        │
│  │ flex flex-col      │          │ p-4  padding       │        │
│  │ flex-row           │          │ m-4  margin        │        │
│  │ grid grid-cols-3   │          │ gap-4 espas        │        │
│  │ justify-center     │          │ space-x-4          │        │
│  │ items-center       │          │ space-y-4          │        │
│  └────────────────────┘          └────────────────────┘        │
│                                                                 │
│  SIZING                           TYPOGRAPHY                    │
│  ┌────────────────────┐          ┌────────────────────┐        │
│  │ w-full w-1/2       │          │ text-sm/base/lg/xl │        │
│  │ h-screen h-64      │          │ font-bold/semibold │        │
│  │ max-w-md           │          │ text-center        │        │
│  │ min-h-screen       │          │ leading-relaxed    │        │
│  └────────────────────┘          └────────────────────┘        │
│                                                                 │
│  COLORS                           EFFECTS                       │
│  ┌────────────────────┐          ┌────────────────────┐        │
│  │ bg-blue-500        │          │ shadow-lg          │        │
│  │ text-gray-700      │          │ rounded-lg         │        │
│  │ border-red-500     │          │ opacity-50         │        │
│  │ hover:bg-blue-600  │          │ transition-all     │        │
│  └────────────────────┘          └────────────────────┘        │
│                                                                 │
│  RESPONSIVE                       STATES                        │
│  ┌────────────────────┐          ┌────────────────────┐        │
│  │ sm: 640px+         │          │ hover:             │        │
│  │ md: 768px+         │          │ focus:             │        │
│  │ lg: 1024px+        │          │ active:            │        │
│  │ xl: 1280px+        │          │ disabled:          │        │
│  └────────────────────┘          └────────────────────┘        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Design Tokens

```
┌─────────────────────────────────────────────────────────────────┐
│                    DESIGN TOKENS                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  KOULÈ                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Prensipal    Sekondè     Aksan       Nèt          Gri  │   │
│  │  ┌─────┐     ┌─────┐    ┌─────┐    ┌─────┐     ┌─────┐ │   │
│  │  │█████│     │█████│    │█████│    │█████│     │░░░░░│ │   │
│  │  │#3b82│     │#8b5c│    │#10b9│    │#fff │     │#6b72│ │   │
│  │  │ f6  │     │ f6  │    │ 81  │    │     │     │ 80  │ │   │
│  │  └─────┘     └─────┘    └─────┘    └─────┘     └─────┘ │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  TYPOGRAPHY                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Heading 1:  text-4xl  font-bold    leading-tight       │   │
│  │  Heading 2:  text-3xl  font-bold    leading-tight       │   │
│  │  Heading 3:  text-2xl  font-semibold leading-snug       │   │
│  │  Body:       text-base font-normal  leading-relaxed     │   │
│  │  Small:      text-sm   font-normal  leading-normal      │   │
│  │  Caption:    text-xs   font-medium  tracking-wide       │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ESPAS                                                          │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  xs:  4px   (p-1, m-1)                                  │   │
│  │  sm:  8px   (p-2, m-2)                                  │   │
│  │  md:  16px  (p-4, m-4)                                  │   │
│  │  lg:  24px  (p-6, m-6)                                  │   │
│  │  xl:  32px  (p-8, m-8)                                  │   │
│  │  2xl: 48px  (p-12, m-12)                                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  SHADOW                                                         │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  sm:   shadow-sm   (subtil)                             │   │
│  │  base: shadow      (defò)                               │   │
│  │  md:   shadow-md   (mwayen)                             │   │
│  │  lg:   shadow-lg   (pwononse)                           │   │
│  │  xl:   shadow-xl   (fò)                                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### shadcn/ui Konpozan

```
┌─────────────────────────────────────────────────────────────────┐
│                  SHADCN/UI KONPOZAN                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  BUTTONS                          INPUTS                        │
│  ┌────────────────────┐          ┌────────────────────┐        │
│  │ [  Default    ]    │          │ ┌──────────────┐   │        │
│  │ [  Secondary ]    │          │ │  Input       │   │        │
│  │ [  Outline   ]    │          │ └──────────────┘   │        │
│  │ [  Ghost     ]    │          │ [Select     ▼]     │        │
│  │ [  Link      ]    │          │ [□] Checkbox       │        │
│  │ [  Destructive]   │          │ (○) Radio          │        │
│  └────────────────────┘          └────────────────────┘        │
│                                                                 │
│  FEEDBACK                         OVERLAY                       │
│  ┌────────────────────┐          ┌────────────────────┐        │
│  │ ┌────────────────┐ │          │ ┌────────────────┐ │        │
│  │ │ ℹ️ Alert Info  │ │          │ │    Dialog      │ │        │
│  │ └────────────────┘ │          │ │   ┌────────┐   │ │        │
│  │ [Toast ═══════════]│          │ │   │Content │   │ │        │
│  │ ████░░░░░ Progress │          │ │   └────────┘   │ │        │
│  │ [◐] Loading       │          │ └────────────────┘ │        │
│  └────────────────────┘          └────────────────────┘        │
│                                                                 │
│  NAVIGATION                       DATA DISPLAY                  │
│  ┌────────────────────┐          ┌────────────────────┐        │
│  │ [Tab1][Tab2][Tab3] │          │ ┌──────┬──────┐    │        │
│  │ ┌──────────────┐   │          │ │ Head │ Head │    │        │
│  │ │ Breadcrumb   │   │          │ ├──────┼──────┤    │        │
│  │ │ Home > Page  │   │          │ │ Cell │ Cell │    │        │
│  │ └──────────────┘   │          │ └──────┴──────┘    │        │
│  │ [Pagination 1 2 3] │          │ ┌───────────────┐  │        │
│  └────────────────────┘          │ │  Card         │  │        │
│                                  │ │  Content      │  │        │
│                                  │ └───────────────┘  │        │
│                                  └────────────────────┘        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Pwompt pou Design System

```
Kreye yon design system konplè ak:

TOKENS:
1. Koulè
   - Prensipal: blue-600
   - Sekondè: slate-600
   - Aksan: amber-500
   - Siksè: green-500
   - Erè: red-500
   - Background: white (light), slate-900 (dark)

2. Typography scale ak font Inter

3. Espas konsistan (4px base unit)

KONPOZAN BAZE:
- Button (5 variant: default, secondary, outline, ghost, destructive)
- Input, Textarea, Select
- Card ak CardHeader, CardContent, CardFooter
- Badge (success, warning, error, info)
- Avatar ak initials fallback

KONPOZAN KONPLÈKS:
- Modal/Dialog ak close button
- Dropdown Menu
- Toast notifications
- Data Table bazik

Tout konpozan dwe sipòte dark mode ak
prefikse "dark:" nan Tailwind
```

---

## 5.5 Rezime Chapit

### Pwen Kle yo

```
┌─────────────────────────────────────────────────────────────────┐
│                      REZIME CHAPIT 5                            │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ✓ KONPOZAN KONPLÈKS                                           │
│    • Atomic Design (Atoms → Molecules → Organisms)             │
│    • Yerachi konpozan byen òganize                             │
│    • Konpozan reitilizab ak props                              │
│                                                                 │
│  ✓ STATE MANAGEMENT                                            │
│    • useState pou eta lokal                                    │
│    • Context API pou eta global                                │
│    • TanStack Query pou eta sèvè                               │
│    • Hooks personnalize (useAuth, useCart)                     │
│                                                                 │
│  ✓ ROUTING                                                     │
│    • React Router pou navigasyon                               │
│    • Wout estatik, dinamik, nested                             │
│    • Layout ak Outlet                                          │
│    • ProtectedRoute pou sekirite                               │
│                                                                 │
│  ✓ DESIGN SYSTEM                                               │
│    • Tailwind CSS pou estil                                    │
│    • Design tokens konsistan                                   │
│    • shadcn/ui konpozan                                        │
│    • Dark mode sipò                                            │
│                                                                 │
├─────────────────────────────────────────────────────────────────┤
│  📚 CHAPIT PWOCHEN: Optimize ak Deploye Lovable                │
└─────────────────────────────────────────────────────────────────┘
```

### Egzèsis Pratik

1. **Egzèsis 1**: Kreye yon AuthContext konplè ak login/logout
2. **Egzèsis 2**: Mete routing pou 5 paj diferan ak 2 layout
3. **Egzèsis 3**: Kreye yon CartContext ak fonksyon add/remove/update
4. **Egzèsis 4**: Devlope 3 konpozan reitilizab (Card, Button, Input)

---

*Pwochen Chapit: Optimize ak Deploye Lovable - Pèfòmans, SEO, ak Hosting*
