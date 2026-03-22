# Billflow — Full Project Workflow

> A comprehensive, stage-by-stage workflow for the **Billflow** freelancer bills dashboard built with React, Recharts, and a sakura-inspired design system.

---

## Table of Contents

1. [Stage 1 — Project Overview & Goals](#stage-1--project-overview--goals)
2. [Stage 2 — Architecture & File Structure](#stage-2--architecture--file-structure)
3. [Stage 3 — Environment Setup](#stage-3--environment-setup)
4. [Stage 4 — Data Layer & Constants](#stage-4--data-layer--constants)
5. [Stage 5 — Utility Functions](#stage-5--utility-functions)
6. [Stage 6 — Design System & Theming](#stage-6--design-system--theming)
7. [Stage 7 — Component Breakdown](#stage-7--component-breakdown)
8. [Stage 8 — State Management](#stage-8--state-management)
9. [Stage 9 — Feature Implementation](#stage-9--feature-implementation)
10. [Stage 10 — Styling & Animations](#stage-10--styling--animations)
11. [Stage 11 — Testing Strategy](#stage-11--testing-strategy)
12. [Stage 12 — Deployment & Production](#stage-12--deployment--production)
13. [Stage 13 — Future Enhancements](#stage-13--future-enhancements)

---

## Stage 1 — Project Overview & Goals

### What is Billflow?
Billflow is a **single-page React application** designed for freelancers to track, manage, and visualize their recurring bills and subscriptions. It provides:

- **Dashboard** — At-a-glance metrics (monthly total, overdue, due soon, paid)
- **Bills Manager** — Full CRUD table with filtering, sorting, and status badges
- **Cashflow View** — 6-month income-vs-bills projections with interactive charts

### Design Philosophy
| Principle | Implementation |
|---|---|
| **Sakura aesthetic** | Purple/violet dark theme with floating petal animations |
| **Freelancer-focused** | Monthly income input, subscription categorization |
| **Zero backend** | All data persisted via `localStorage` |
| **Single-file architecture** | Entire app in one JSX file for portability |

### Target Users
- Freelancers managing multiple SaaS subscriptions
- Solo developers tracking recurring business expenses
- Anyone wanting a beautiful, lightweight bill tracker

---

## Stage 2 — Architecture & File Structure

### Current Architecture
The entire app lives in a **single file**: [bills-dashboard.jsx](file:///c:/Users/firef/Downloads/bills-dashboard.jsx)

```mermaid
graph TD
    A["bills-dashboard.jsx"] --> B["SVG Icons (Petal, Icons object)"]
    A --> C["Data Constants (CATEGORIES, SEED_BILLS, etc.)"]
    A --> D["Utility Functions (toMonthly, getDaysOverdue, etc.)"]
    A --> E["App Component"]
    A --> F["Styles Object (S)"]
    E --> G["Dashboard View"]
    E --> H["Bills View"]
    E --> I["Cashflow View"]
    E --> J["Modal (Add/Edit)"]
    E --> K["Toast Notifications"]
```

### Internal Organization (by line range)

| Section | Lines | Description |
|---|---|---|
| SVG Icons | 4–110 | [Petal](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#4-13) component + `Icons` object with 9 inline SVGs |
| Data & Constants | 112–170 | Categories, frequencies, colors, seed data, floating petals config |
| Utility Functions | 143–159 | [toMonthly](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#143-150), [getDaysOverdue](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#150-154), [getDaysUntilDue](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#154-159), `fmt` |
| App Component | 172–576 | Main component with all views, state, and handlers |
| Styles Object | 579–634 | Complete `S` style dictionary |

### Dependencies

| Package | Version | Purpose |
|---|---|---|
| `react` | 18+ | UI framework |
| `recharts` | 2.x | Charts (`ComposedChart`, `Bar`, `Line`, `XAxis`, `YAxis`, etc.) |

---

## Stage 3 — Environment Setup

### Prerequisites
- **Node.js** ≥ 16
- **npm** or **yarn**
- A React project scaffold (Vite recommended)

### Setup Steps

```bash
# 1. Create a new Vite React project
npx -y create-vite@latest billflow-app -- --template react
cd billflow-app

# 2. Install Recharts
npm install recharts

# 3. Replace src/App.jsx with the bills-dashboard.jsx content
# Copy the default export from bills-dashboard.jsx into App.jsx

# 4. Run the dev server
npm run dev
```

### Google Fonts
The app loads two fonts via CSS `@import` inside the inline `<style>` tag:
- **Outfit** (weights: 300, 400, 500, 600) — UI text
- **DM Mono** (weights: 400, 500) — Numeric/monospace values

> [!NOTE]
> These fonts are loaded at runtime via Google Fonts CDN. No local installation is needed.

---

## Stage 4 — Data Layer & Constants

### Categories & Colors
8 predefined bill categories, each with a curated color:

| Category | Color | Hex |
|---|---|---|
| Cloud & Hosting | 🟣 Indigo | `#818cf8` |
| Design Tools | 🩷 Fuchsia | `#e879f9` |
| Productivity | 💜 Purple | `#c084fc` |
| Communication | 🩵 Cyan | `#67e8f9` |
| Dev Tools | 🌸 Pink | `#f0abfc` |
| Finance | 💎 Violet | `#a78bfa` |
| Marketing | ❤️ Rose | `#fb7185` |
| Other | ⬜ Slate | `#94a3b8` |

### Bill Schema
Each bill object follows this shape:

```javascript
{
  id: Number,          // unique identifier (Date.now() for new bills)
  name: String,        // e.g. "AWS Hosting"
  category: String,    // one of CATEGORIES
  amount: Number,      // raw cost in the bill's frequency
  frequency: String,   // "monthly" | "quarterly" | "annually" | "weekly"
  dueDay: Number,      // day of month (1-31)
  paid: Boolean        // payment status for current period
}
```

### Seed Data
12 pre-populated bills covering realistic freelancer subscriptions (AWS, Adobe, Figma, GitHub, Notion, Slack, Vercel, Zoom, Linear, Loom, 1Password, Dropbox).

### Floating Petals Config
18 randomly generated petal objects for the background animation, each with:
- Random horizontal position (`x`)
- Random animation delay and duration
- Random size (8–22px) and opacity (0.08–0.20)

---

## Stage 5 — Utility Functions

### Core Helpers

| Function | Purpose | Logic |
|---|---|---|
| [toMonthly(bill)](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#143-150) | Normalizes any frequency to monthly cost | weekly ×4.33, quarterly ÷3, annually ÷12 |
| [getDaysOverdue(bill)](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#150-154) | Calculates days past due date | Compares `dueDay` in current month to today |
| [getDaysUntilDue(bill)](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#154-159) | Calculates days until next due date | If past this month, rolls to next month |
| `fmt(number)` | Formats currency | `$X,XXX.XX` via `toLocaleString` |

### Edge Cases Handled
- **Weekly bills**: Approximated at 4.33 weeks/month
- **Past due dates**: [getDaysUntilDue](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#154-159) automatically rolls to next month
- **Overdue calculation**: Returns 0 if not yet past due

---

## Stage 6 — Design System & Theming

### Color Palette

| Token | Value | Usage |
|---|---|---|
| Background | `#0e0618` | Page and body background |
| Surface | `rgba(20,6,40,0.7)` | Cards, tables, modals |
| Sidebar | `rgba(20,6,40,0.9)` | Sidebar panel |
| Primary | `#c084fc` / `#e879f9` | Accents, active states, petals |
| Text Primary | `#ede9fe` / `#f5f3ff` | Headings, values |
| Text Secondary | `#7c6a8a` / `#6b5a7e` | Labels, captions |
| Text Muted | `#4a3d5c` | Timestamps, subtle text |
| Danger | `#db2777` / `#fda4af` | Overdue alerts |
| Success | `#6ee7b7` / `rgba(6,78,59,0.3)` | Paid status badges |

### Typography

| Element | Font | Weight | Size |
|---|---|---|---|
| Body text | Outfit | 400 | 12–13px |
| Headings | Outfit | 600 | 16–26px |
| Numeric values | DM Mono | 500–600 | 11–20px |
| Labels | DM Mono | 400 | 10–11px |

### Border & Radius System
- Cards: `border-radius: 14px`
- Buttons: `border-radius: 10px`
- Badges: `border-radius: 20px` (pill shape)
- Inputs: `border-radius: 8px`
- All borders use semi-transparent purple: `rgba(124,58,237,0.15)`

### Glassmorphism
Applied via `backdropFilter: "blur(8px)"` on cards and `blur(12px)` on the sidebar, combined with semi-transparent backgrounds.

---

## Stage 7 — Component Breakdown

### Visual Component Map

```mermaid
graph TD
    App["App()"] --> Sidebar
    App --> Main
    App --> Modal
    App --> Toast

    Sidebar --> Logo["Logo (Petal + Branding)"]
    Sidebar --> Nav["Navigation (3 items)"]
    Sidebar --> Alert["Overdue Alert Chip"]
    Sidebar --> Income["Income Input"]

    Main --> Header["Page Header + Add Button"]
    Main --> Dashboard["Dashboard View"]
    Main --> Bills["Bills View"]
    Main --> Cashflow["Cashflow View"]

    Dashboard --> Metrics["4 Metric Cards"]
    Dashboard --> OverdueAlerts["Overdue Alerts Panel"]
    Dashboard --> DueThisWeek["Due This Week"]
    Dashboard --> CategoryBreakdown["Category Breakdown"]
    Dashboard --> CashflowChart["6-Month Chart"]

    Bills --> Filters["Category Filter + Sort"]
    Bills --> Table["Bills Table"]

    Cashflow --> IncomeInput2["Income Input"]
    Cashflow --> BigChart["Income vs Bills Chart"]
    Cashflow --> Summary["Monthly Summary Table"]
    Cashflow --> CatBreakdown2["Category Breakdown"]
```

### Key Sub-Components

#### [Petal](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#4-13) (Lines 5–12)
A decorative sakura petal SVG composed of 3 rotated ellipses and a center circle. Used as:
- Logo accent
- Metric card decoration
- Date label icon
- Toast notification icon
- Floating background particles

#### `Icons` Object (Lines 15–110)
9 inline SVG icon functions, each accepting a color parameter:

| Icon | Usage |
|---|---|
| [dashboard](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#16-32) | Nav — Star wand icon |
| [bills](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#32-52) | Nav — Ribbon bow icon |
| [cashflow](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#52-72) | Nav — Faceted gem icon |
| [add](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#72-77) | Add bill button (+) |
| [check](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#77-82) | Mark as paid (✓) |
| [edit](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#82-88) | Edit bill (pencil) |
| [trash](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#88-94) | Delete bill (bin) |
| [undo](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#94-99) | Undo paid status |
| [alert](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#99-105) | Overdue warnings (△) |
| [close](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#105-110) | Modal close (×) |

---

## Stage 8 — State Management

### State Variables

| State | Type | Default | Purpose |
|---|---|---|---|
| [bills](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#32-52) | `Array<Bill>` | `SEED_BILLS` (or localStorage) | All bills data |
| `view` | `String` | `"dashboard"` | Current active view |
| `modal` | `null \| "add" \| Bill` | `null` | Modal state (closed, add, or edit) |
| `income` | `Number` | `9000` | Monthly income estimate |
| `form` | `Object` | Empty bill template | Form fields for add/edit |
| `filterCat` | `String` | `"All"` | Category filter for bills view |
| `sortBy` | `String` | `"dueDay"` | Sort criteria for bills view |
| `toast` | `String \| null` | `null` | Toast notification message |

### Derived State (useMemo)

| Computed | Dependency | Description |
|---|---|---|
| `overdue` | [bills](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#32-52) | Unpaid bills past their due date |
| `dueSoon` | [bills](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#32-52) | Unpaid bills due within 7 days |
| `paid` | [bills](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#32-52) | All paid bills |
| `monthly` | [bills](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#32-52) | Total monthly cost (all frequencies normalized) |
| `overdueTotal` | `overdue` | Sum of overdue bill amounts |
| `dueSoonTotal` | `dueSoon` | Sum of due-soon bill amounts |
| `paidTotal` | `paid` | Sum of paid bill amounts |
| `catTotals` | `bills, monthly` | Category-level spending breakdown |
| [cashflow](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#52-72) | `monthly, income` | 6-month income/bills/net projection |
| `filteredBills` | `bills, filterCat, sortBy` | Filtered & sorted bills for table |

### Persistence
- **Save**: `useEffect` writes [bills](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#32-52) to `localStorage` key `"sakura_bills"` on every change
- **Load**: `useState` initializer reads from `localStorage`, falls back to `SEED_BILLS`
- **Error handling**: Both read and write are wrapped in `try/catch`

---

## Stage 9 — Feature Implementation

### 9.1 — Dashboard View
The default view showing 4 key areas:

#### Metric Cards (4-column grid)
| Card | Value | Sub-text | Accent |
|---|---|---|---|
| Monthly total | Sum of all bills (normalized) | `{n} active bills` | `#7c3aed` |
| Overdue | Sum of overdue amounts | `{n} past due` | `#db2777` |
| Due this week | Sum of due-soon amounts | `{n} upcoming` | `#9333ea` |
| Paid | Sum of paid amounts | `{n} of {total}` | `#0891b2` |

#### Overdue Alerts Panel
- Conditionally rendered when `overdue.length > 0`
- Shows each overdue bill with name, days overdue, amount, and a "mark paid" button
- Pink/rose color scheme to draw attention

#### Due This Week Card
- Lists unpaid bills due within 7 days
- Shows category dot, name, due day, frequency, amount, and status badge

#### Category Breakdown Card
- Horizontal bar chart showing spending by category
- Ordered by highest spend first
- Shows category name, proportional bar, and monthly amount

#### 6-Month Cashflow Chart (Recharts)
- `ComposedChart` with `Bar` (income, bills) and `Line` (net)
- Responsive container, custom dark tooltip
- Legend with color swatches

### 9.2 — Bills View
Full bill management interface:

#### Filters & Sorting
- **Category filter**: Dropdown with "All categories" + 8 categories
- **Sort by**: Due date, Amount, Name, or Status
- **Summary**: Shows count and monthly total of filtered bills

#### Bills Table
| Column | Content |
|---|---|
| Bill | Category dot + name (strikethrough if paid) |
| Category | Category name |
| Frequency | Capitalized frequency text |
| Amount | Formatted currency (DM Mono) |
| Status | Dynamic badge (paid/overdue/urgent/soon/upcoming) |
| Actions | 3 icon buttons: toggle paid, edit, delete |

#### Status Badge Logic
```
if paid       → ✦ paid         (green)
if overdue    → {n}d overdue   (red/rose)
if ≤3 days    → due in {n}d    (orange — urgent)
if ≤7 days    → due in {n}d    (yellow — soon)
else          → day {dueDay}   (muted — upcoming)
```

### 9.3 — Cashflow View
Financial projection tools:

- **Income input** at the top
- **Large chart**: Same as dashboard but taller (280px vs 220px)
- **Monthly summary table**: 6 months of income, bills, and net (color-coded positive/negative)
- **Category breakdown**: Same as dashboard with percentages and monthly amounts

### 9.4 — Add/Edit Modal
- Triggered via [openAdd()](file:///c:/Users/firef/Downloads/bills-dashboard.jsx#221-222) or `openEdit(bill)`
- Fields: Name, Amount, Category (select), Frequency (select), Due Day (1–31)
- Save validates `name` is non-empty and `amount` is truthy
- Delete button shown only in edit mode
- Backdrop click or close button dismisses

### 9.5 — Toast Notifications
- Auto-dismissing after 2.8 seconds
- Shows on: add, edit, delete, toggle paid
- Fixed bottom-right position with petal icon

---

## Stage 10 — Styling & Animations

### CSS Animations

| Animation | Keyframes | Used For |
|---|---|---|
| `fadeUp` | `opacity: 0, translateY(12px)` → `1, 0` | View transitions, metric cards |
| `petalFall` | Fall from top, rotate 720°, drift 40px right | Background floating petals |
| `slideUp` | `opacity: 0, translateY(16px)` → `1, 0` | Modal entrance, toast |

### Staggered Animations
Metric cards use staggered `animation-delay` via the index: `i * 0.07s`

### Interactive Effects
- Input focus: Purple glow outline (`box-shadow: 0 0 0 3px rgba(192,132,252,0.1)`)
- Buttons: `transition: all 0.2s` for hover smoothness
- Table rows: `transition: background 0.15s`
- Category bars: `transition: width 0.8s cubic-bezier(0.4,0,0.2,1)`

### Custom Scrollbar
- Width: 5px
- Track: `#0e0618` (matches background)
- Thumb: `rgba(192,132,252,0.2)` with 3px radius

---

## Stage 11 — Testing Strategy

### Unit Tests (Recommended)
```
✦ toMonthly()      — verify all 4 frequency conversions
✦ getDaysOverdue()  — test past, today, future due dates
✦ getDaysUntilDue() — test rollover to next month
✦ fmt()             — currency formatting edge cases
```

### Component Tests (React Testing Library)
```
✦ Dashboard renders 4 metric cards
✦ Overdue alert panel appears only when bills are overdue
✦ Bills table renders correct number of rows
✦ Filter by category reduces visible bills
✦ Sort by amount orders bills correctly
✦ Add bill modal opens and closes
✦ Edit bill pre-fills form correctly
✦ Toggle paid updates bill status
✦ Delete bill removes from list
✦ Toast appears and auto-dismisses
```

### Visual/Manual Testing
```
✦ Verify sakura petal animation runs smoothly
✦ Check responsive behavior at various widths
✦ Confirm localStorage persistence across refreshes
✦ Validate Recharts tooltip styling
✦ Test with 0 bills (empty state)
✦ Test with many bills (50+) for performance
```

---

## Stage 12 — Deployment & Production

### Build for Production
```bash
npm run build
```

### Recommended Hosting
| Platform | Notes |
|---|---|
| **Vercel** | Zero-config for Vite/React, instant deploys |
| **Netlify** | Drag-and-drop or Git integration |
| **GitHub Pages** | Free, add `base` config to `vite.config.js` |

### Pre-Deploy Checklist
- [ ] Remove `console.log` statements
- [ ] Test localStorage fallback (private browsing)
- [ ] Verify Google Fonts load correctly
- [ ] Check all SVG icons render at various sizes
- [ ] Validate Recharts renders without errors
- [ ] Test on Chrome, Firefox, Safari, Edge

---

## Stage 13 — Future Enhancements

### Recommended Next Steps

| Priority | Enhancement | Description |
|---|---|---|
| 🔴 High | **Component splitting** | Break into separate files: `Sidebar.jsx`, `Dashboard.jsx`, `BillsTable.jsx`, `CashflowView.jsx`, `Modal.jsx` |
| 🔴 High | **CSS Modules / styled-components** | Move inline styles to proper CSS solution |
| 🟡 Medium | **Responsive design** | Add mobile layout with collapsible sidebar |
| 🟡 Medium | **Data export** | CSV/PDF export of bills and cashflow |
| 🟡 Medium | **Bill reminders** | Browser notifications for upcoming due dates |
| 🟢 Low | **Dark/Light toggle** | Add theme switcher |
| 🟢 Low | **Currency selection** | Support USD, EUR, GBP, etc. |
| 🟢 Low | **Multi-month tracking** | Historical paid/unpaid records per month |
| 🟢 Low | **Backend integration** | Sync with Supabase/Firebase for cross-device access |

### Proposed File Structure (After Refactor)
```
src/
├── App.jsx
├── index.css
├── components/
│   ├── Sidebar.jsx
│   ├── Dashboard.jsx
│   ├── BillsTable.jsx
│   ├── CashflowView.jsx
│   ├── Modal.jsx
│   ├── Toast.jsx
│   └── icons/
│       ├── Petal.jsx
│       └── Icons.jsx
├── hooks/
│   └── useBills.js
├── utils/
│   ├── calculations.js
│   └── formatters.js
├── data/
│   ├── categories.js
│   └── seedBills.js
└── styles/
    ├── theme.js
    └── animations.css
```

---

> ✦ *This workflow documents the complete lifecycle of the Billflow project. Each stage can be revisited independently as the project evolves.*
