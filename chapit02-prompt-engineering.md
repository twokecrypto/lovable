# Kominote TWOKECRYPTO
# Chapit 2: Fondasyon Prompt Engineering

## Objektif Aprantisaj
Nan fen chapit sa a, w ap kapab:
- Konprann kisa prompt engineering ye ak enpòtans li
- Aplike prensip fondamantal pou ekri bon prompt
- Itilize teknik avanse pou pi bon rezilta
- Kreye prompt espesyalman pou devlopman kòd

---

## 2.1 Kisa Prompt Engineering Ye?

**Prompt Engineering** se atizay ak syans kreye enstriksyon efikas pou kominike ak modèl AI tankou ChatGPT, Claude, oswa zouti tankou Lovable.

### Dyagram: Pwosesis Prompt

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        PWOSESIS PROMPT                                   │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│   ANTRE                        PWOSESIS                        SÒTI     │
│                                                                          │
│  ┌─────────┐              ┌─────────────┐              ┌─────────────┐ │
│  │ PROMPT  │              │             │              │   REZILTA   │ │
│  │         │ ────────────►│   MODÈL AI  │────────────► │             │ │
│  │ (Tèks)  │              │             │              │  (Kòd/Tèks) │ │
│  └─────────┘              └─────────────┘              └─────────────┘ │
│       │                          │                           │          │
│       │                          │                           │          │
│       ▼                          ▼                           ▼          │
│  ┌─────────┐              ┌─────────────┐              ┌─────────────┐ │
│  │ Kalite  │              │ Konpreyansyon│              │   Kalite    │ │
│  │ Prompt  │     =        │     AI      │      =       │   Output    │ │
│  │         │              │             │              │             │ │
│  └─────────┘              └─────────────┘              └─────────────┘ │
│                                                                          │
│   BON PROMPT ──────────────────────────────────► BON REZILTA            │
│   MOVE PROMPT ─────────────────────────────────► MOVE REZILTA           │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Poukisa Li Enpòtan

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    ENPÒTANS PROMPT ENGINEERING                           │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  MOVE PROMPT:                         BON PROMPT:                       │
│  ┌────────────────────────┐          ┌────────────────────────┐        │
│  │ "Kreye yon fòm"        │          │ "Kreye yon fòm          │        │
│  │                        │          │  kontak ak:             │        │
│  └──────────┬─────────────┘          │  - Non (required)       │        │
│             │                        │  - Email (validated)    │        │
│             ▼                        │  - Mesaj (textarea)     │        │
│  ┌────────────────────────┐          │  - Bouton soumèt ble    │        │
│  │ REZILTA:               │          │  - Validation error     │        │
│  │ - Fòm baz              │          │    messages             │        │
│  │ - Pa gen validation    │          │  Style: moderne,        │        │
│  │ - Pa gen error handling│          │  rounded corners"       │        │
│  │ - Design jeneral       │          └──────────┬─────────────┘        │
│  └────────────────────────┘                     │                       │
│                                                  ▼                       │
│                                      ┌────────────────────────┐        │
│                                      │ REZILTA:               │        │
│                                      │ - Fòm konplè           │        │
│                                      │ - Validation proper    │        │
│                                      │ - Error messages       │        │
│                                      │ - Design pwofesyonèl   │        │
│                                      └────────────────────────┘        │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2.2 Prensip Fondamantal yo

### 5 Pilye Prompt Efikas

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    5 PILYE PROMPT EFIKAS                                 │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│         ┌─────────────────────────────────────────────────┐             │
│         │                                                 │             │
│         │    ┌───────┐                                   │             │
│         │    │   1   │  KLÈTE (Clarity)                  │             │
│         │    └───────┘  Di egzakteman sa ou vle          │             │
│         │                                                 │             │
│         │    ┌───────┐                                   │             │
│         │    │   2   │  KONTÈKS (Context)                │             │
│         │    └───────┘  Bay background enfòmasyon        │             │
│         │                                                 │             │
│         │    ┌───────┐                                   │             │
│         │    │   3   │  ESPESIFISITE                     │             │
│         │    └───────┘  Detay presiz, pa vag             │             │
│         │                                                 │             │
│         │    ┌───────┐                                   │             │
│         │    │   4   │  EGZANP (Examples)                │             │
│         │    └───────┘  Montre sa ou vle                 │             │
│         │                                                 │             │
│         │    ┌───────┐                                   │             │
│         │    │   5   │  FORMAT                           │             │
│         │    └───────┘  Espesifye estrikti output        │             │
│         │                                                 │             │
│         └─────────────────────────────────────────────────┘             │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Egzanp Pratik

```
┌─────────────────────────────────────────────────────────────────────────┐
│                      EGZANP: 5 PILYE YO                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  PROMPT MOVE (Pa gen pilye yo):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ "Kreye yon paj"                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  PROMPT BON (Ak tout pilye yo):                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  [KLÈTE]                                                        │   │
│  │  Kreye yon paj landing pou yon aplikasyon fitness.              │   │
│  │                                                                  │   │
│  │  [KONTÈKS]                                                      │   │
│  │  App la rele "FitHaiti" - li ede moun swiv egzèsis yo.         │   │
│  │  Target audience: jèn 18-35 an nan Ayiti.                       │   │
│  │                                                                  │   │
│  │  [ESPESIFISITE]                                                 │   │
│  │  Paj la dwe genyen:                                             │   │
│  │  - Hero section ak headline atirans                             │   │
│  │  - 3 features ak icons                                          │   │
│  │  - Testimonials section (3 reviews)                             │   │
│  │  - CTA button pou download app                                  │   │
│  │  - Footer ak links sosyal                                       │   │
│  │                                                                  │   │
│  │  [EGZANP]                                                       │   │
│  │  Style tankou: nike.com landing page                            │   │
│  │  Koulè: Ble (#1E40AF), Orans (#F97316)                         │   │
│  │                                                                  │   │
│  │  [FORMAT]                                                       │   │
│  │  Itilize React ak Tailwind CSS.                                 │   │
│  │  Mobile-first design.                                           │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2.3 Teknik Avanse pou Prompt

### Teknik 1: Chain of Thought (Chèn Panse)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     CHAIN OF THOUGHT                                     │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Mande AI panse etap pa etap:                                           │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ PROMPT:                                                          │   │
│  │                                                                  │   │
│  │ "Pou kreye yon sistèm checkout, panse etap pa etap:             │   │
│  │                                                                  │   │
│  │  Etap 1: Ki enfòmasyon nou bezwen kolekte?                      │   │
│  │  Etap 2: Ki validation nou dwe fè?                              │   │
│  │  Etap 3: Kijan nou kalkile total?                               │   │
│  │  Etap 4: Ki error handling nou bezwen?                          │   │
│  │  Etap 5: Kijan nou konfime kòmand lan?                          │   │
│  │                                                                  │   │
│  │  Apre sa, kreye kòd la."                                        │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  REZILTA: AI panse plis, bay solisyon pi konplè                        │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Teknik 2: Few-Shot Learning

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       FEW-SHOT LEARNING                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Bay egzanp sa ou vle anvan ou mande:                                   │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │ PROMPT:                                                          │   │
│  │                                                                  │   │
│  │ "Men egzanp button style mwen vle:                              │   │
│  │                                                                  │   │
│  │  Egzanp 1 - Primary:                                            │   │
│  │  <button className="bg-blue-600 text-white px-6 py-3           │   │
│  │           rounded-lg hover:bg-blue-700">                        │   │
│  │    Click Me                                                      │   │
│  │  </button>                                                       │   │
│  │                                                                  │   │
│  │  Egzanp 2 - Secondary:                                          │   │
│  │  <button className="border-2 border-blue-600 text-blue-600     │   │
│  │           px-6 py-3 rounded-lg hover:bg-blue-50">               │   │
│  │    Learn More                                                    │   │
│  │  </button>                                                       │   │
│  │                                                                  │   │
│  │  Kounye a kreye yon danger button ak yon success button         │   │
│  │  nan menm style sa a."                                          │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Teknik 3: Role Prompting

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        ROLE PROMPTING                                    │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Bay AI yon wòl espesifik:                                              │
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  "Ou se yon Senior React Developer ak 10 an eksperyans.         │   │
│  │   Ou espesyalize nan:                                           │   │
│  │   - Performance optimization                                     │   │
│  │   - Clean code principles                                        │   │
│  │   - TypeScript best practices                                    │   │
│  │                                                                  │   │
│  │   Revize kòd sa a epi bay rekòmandasyon pou amelyore li..."     │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  WÒL YO KA ITILIZE:                                                     │
│  ┌────────────────────────┬────────────────────────────────────────┐   │
│  │ Wòl                    │ Pou kisa                               │   │
│  ├────────────────────────┼────────────────────────────────────────┤   │
│  │ Senior Developer       │ Code quality, architecture             │   │
│  │ UX Designer            │ User experience, accessibility         │   │
│  │ Security Expert        │ Vulnerability, best practices          │   │
│  │ Performance Engineer   │ Optimization, caching                  │   │
│  │ Technical Writer       │ Documentation, comments                │   │
│  └────────────────────────┴────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2.4 Prompt pou Devlopman Kòd

### Template Prompt pou Lovable

```
┌─────────────────────────────────────────────────────────────────────────┐
│                   TEMPLATE PROMPT POU LOVABLE                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ## KONTÈKS                                                     │   │
│  │  [Dekri pwojè a ak background]                                  │   │
│  │                                                                  │   │
│  │  ## OBJEKTIF                                                    │   │
│  │  [Sa ou vle kreye egzakteman]                                   │   │
│  │                                                                  │   │
│  │  ## FONKSYONALITE                                               │   │
│  │  - Feature 1: [deskripsyon]                                     │   │
│  │  - Feature 2: [deskripsyon]                                     │   │
│  │  - Feature 3: [deskripsyon]                                     │   │
│  │                                                                  │   │
│  │  ## DESIGN                                                      │   │
│  │  - Style: [modèn, minimalist, colorful, etc.]                  │   │
│  │  - Koulè prensipal: [hex codes]                                 │   │
│  │  - Typography: [font preferences]                               │   │
│  │                                                                  │   │
│  │  ## TEKNIK                                                      │   │
│  │  - Framework: [React, etc.]                                     │   │
│  │  - State: [local state, context, etc.]                         │   │
│  │  - API: [Supabase integration si nesesè]                       │   │
│  │                                                                  │   │
│  │  ## KONTRÈNT                                                    │   │
│  │  - [Limitasyon oswa règ espesifik]                             │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Egzanp Konplè

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    EGZANP PROMPT KONPLÈ                                  │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                                                                  │   │
│  │  ## KONTÈKS                                                     │   │
│  │  Mwen ap kreye yon aplikasyon pou restoran nan Pòtoprens.       │   │
│  │  App la pèmèt kliyan wè meni a epi fè kòmand online.           │   │
│  │                                                                  │   │
│  │  ## OBJEKTIF                                                    │   │
│  │  Kreye paj meni a ki montre tout plat yo kategorize.            │   │
│  │                                                                  │   │
│  │  ## FONKSYONALITE                                               │   │
│  │  - Filtè pa kategori (Diri, Vyann, Bwason, Desè)               │   │
│  │  - Search bar pou chèche plat                                   │   │
│  │  - Card pou chak plat ak foto, non, pri, deskripsyon           │   │
│  │  - Bouton "Add to Cart" sou chak card                          │   │
│  │  - Badge pou plat popilè                                        │   │
│  │                                                                  │   │
│  │  ## DESIGN                                                      │   │
│  │  - Style: Modern, appetizing, clean                             │   │
│  │  - Koulè: Orange (#F97316), Cream (#FEF3C7)                    │   │
│  │  - Dark mode support                                            │   │
│  │  - Responsive (mobile first)                                    │   │
│  │                                                                  │   │
│  │  ## TEKNIK                                                      │   │
│  │  - React ak TypeScript                                          │   │
│  │  - Tailwind CSS pou styling                                     │   │
│  │  - useState pou filter state                                    │   │
│  │  - Data ap soti nan yon array (mock data pou kounye a)         │   │
│  │                                                                  │   │
│  │  ## KONTRÈNT                                                    │   │
│  │  - Pa itilize external libraries                               │   │
│  │  - Aksesib (ARIA labels)                                        │   │
│  │  - Maximum 3 kolonn sou desktop                                 │   │
│  │                                                                  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2.5 Rezime Chapit

### Checklist Prompt Efikas

```
┌─────────────────────────────────────────────────────────────────────────┐
│                    CHECKLIST PROMPT EFIKAS                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  Anvan ou voye prompt ou:                                               │
│                                                                          │
│  ☐ Klète: Èske prompt la klè epi san anbiguite?                        │
│  ☐ Kontèks: Èske mwen bay ase background?                              │
│  ☐ Espesifik: Èske mwen detaye sa mwen vle?                            │
│  ☐ Egzanp: Èske mwen bay egzanp si nesesè?                             │
│  ☐ Format: Èske mwen espesifye format output?                          │
│  ☐ Kontrènt: Èske mwen mansyone limitasyon yo?                         │
│  ☐ Teknik: Èske mwen presise teknoloji yo?                             │
│                                                                          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Pwen Kle yo

1. **Prompt engineering** se konpetans kritik pou devlopman otonòm - pi bon prompt = pi bon rezilta.

2. **5 pilye yo** (Klète, Kontèks, Espesifisite, Egzanp, Format) amelyore kalite prompt ou.

3. **Teknik avanse** tankou Chain of Thought, Few-Shot, ak Role Prompting bay rezilta siperyè.

4. **Template yo** ede ou pa bliye eleman enpòtan nan prompt ou.

### Tèm Kle yo

| Tèm | Definisyon |
|-----|------------|
| **Prompt** | Enstriksyon/kesyon bay AI |
| **Chain of Thought** | Mande AI rezone etap pa etap |
| **Few-Shot** | Bay egzanp anvan mande |
| **Role Prompting** | Bay AI yon pèsonaj/wòl |
| **Context Window** | Kantite tèks AI ka pwosesis |

---

*Chapit Avan: [Chapit 1: Entwodiksyon](chapit01-entwodiksyon.md)*

*Pwochen Chapit: [Chapit 3: Achitekti Sistèm Otonòm](chapit03-achitekti.md)*
