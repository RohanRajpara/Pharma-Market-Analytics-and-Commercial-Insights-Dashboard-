# Global Biopharma Commercial Intelligence Platform

An enterprise-grade commercial intelligence and portfolio analytics dashboard designed for life sciences executives, market access teams, brand managers, and commercial strategy leads.

This platform tracks multi-year pharmaceutical portfolio trajectories across **13 global markets**, analyzing brand vs. generic volume dynamics, Loss of Exclusivity (LOE) patent cliff erosion curves, Gross-to-Net (GTN) pricing concessions, and Health Technology Assessment (HTA) regulatory frameworks.

---

## 🚀 Key Features & Modules

### 1. 📊 Executive Commercial Overview
* **Real-time Trajectory KPIs**: Portfolio Net Revenue, Total Dispensed Units (TRx), Average Selling Price (ASP), and Blended GTN Realization Margin.
* **Volume vs. Revenue Bridges**: Disaggregates commercial performance between volume growth (demand) and price realization (contracting & rebates).
* **Multi-Year Trend Analysis**: Interactive charts tracking historical trajectory (2024–2026 YTD) with YoY and CAGR computations.

### 2. 💊 Product & Loss of Exclusivity (LOE) Analysis
* **Patent Expiry Tracking**: Tracks impending and historical LOE events across key therapeutic classes.
* **Generic Erosion S-Curves**: Visualizes post-LOE revenue and volume erosion over 6, 12, 18, and 24-month horizons.
* **Molecule Deep-Dives**: Detailed modal breakdown for individual brand molecules (`Oncolux`, `CardioCor`, `ImmunoShield`, `GlycoGuard`, `HemoFactor`, `NeuroCalm`, `PulmoBreathe`).

### 3. 🌐 13-Market Geographic & HTA Trends
* **Cross-Country Pricing Benchmarks**: Evaluates Net ASP and GTN margins across US, China, Germany, Japan, France, UK, Italy, Spain, Canada, Brazil, India, Australia, and South Korea.
* **HTA Body Governance Integration**: Detailed market access profiles for regulatory bodies including **NICE** (UK), **G-BA / IQWiG** (Germany), **HAS** (France), **NRDL** (China), **MHLW / Chuikyo** (Japan), **CADTH** (Canada), and **PBAC** (Australia).
* **Reference Pricing Risk Index**: Monitors International Reference Pricing (IRP) exposure and parallel trade dynamics across European and Asian markets.

### 4. 🎯 Prioritized Commercial Opportunities & Threats
* **Actionable Executive Matrix**: 6 high-impact strategic items categorized into Growth Opportunities (e.g., US Oncology Sub-Q conversion, China NRDL volume expansion) and Revenue Threats (e.g., AMNOG re-assessment, IRA Medicare price negotiation, biosimilar tender competition).
* **Estimated Financial Impact & Ownership**: Quantified bottom-line risk/upside with assigned functional owners.

### 5. 🗄️ SQL Query Bank & KPI Methodology
* **Transparent KPI Formula Engine**: Detailed mathematical definitions and deterministic SQL query implementations for Gross-to-Net Realization, Market Share %, Days Sales Outstanding (DSO), and TRx Volume growth.

### 6. 🔍 Zero-Barrier Discovery & Slicers
* **Smart Search with Autocomplete**: Real-time search with interactive suggestions for non-specialist users.
* **1-Click Discovery Chips**: Instant scenario filtering for high-impact molecules (e.g., `Oncolux`, `CardioCor`), therapeutic areas, and key markets.
* **Dynamic Multi-Dimensional Slicers**: Filter concurrently by Country, Year/Period, Therapeutic Area, Drug Type (Brand vs. Generic), Payer Channel, and Territory.

---

## 🛠️ Tech Stack & Architecture

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Framework** | **React 19** | Modern UI component rendering with React Hooks & strict type boundaries |
| **Language** | **TypeScript 5.8** | Full static type safety across data schemas, KPIs, and filter states |
| **Build Tool** | **Vite 6** | Fast development server and optimized production bundler |
| **Styling** | **Tailwind CSS v4** | Clean, high-contrast, accessible utility-first design system |
| **Data Visualizations** | **Recharts 3.x** | Interactive area, bar, line, and dual-axis financial charts |
| **Icons** | **Lucide React** | Consistent, lightweight SVG icon system |
| **Animations** | **Motion (`motion/react`)** | Fluid entering transitions, drawer slides, and modal overlays |
| **Data Engine** | **TypeScript / In-Memory Warehouse** | Deterministic biopharma dataset with guarded math (`NaN`/`Infinity` safe) |

---

## 📁 Project Directory Structure

```text
├── src/
│   ├── components/
│   │   ├── Sidebar.tsx                # Left navigation, quick scenario presets, sync tools
│   │   ├── Navbar.tsx                 # Top app bar, active scope indicators, modal triggers
│   │   ├── FilterBar.tsx              # Dynamic multi-dimensional slicers & smart search dropdown
│   │   ├── ExecutiveOverview.tsx      # Module 1: Executive KPI cards, trajectory & bridge charts
│   │   ├── ProductPerformance.tsx     # Module 2: Brand vs Generic metrics & LOE erosion curves
│   │   ├── GeographicTrends.tsx       # Module 3: 13-market HTA matrices & pricing benchmarks
│   │   ├── OpportunitiesThreats.tsx   # Module 4: Prioritized strategic risks & growth plans
│   │   ├── SqlMethodology.tsx         # Module 5: Deterministic SQL query bank & metric formulas
│   │   ├── ProductDetailModal.tsx     # Molecule deep-dive dialog with GTN breakdown
│   │   ├── ClientBriefingModal.tsx    # Executive leave-behind & briefing summary
│   │   ├── ProjectGuideModal.tsx      # User guide & scenario testing playbook
│   │   ├── FAQSection.tsx             # Domain glossary & methodology FAQ
│   │   ├── EmptyState.tsx             # Graceful fallback state with 1-click reset
│   │   └── SkeletonLoader.tsx         # Smooth loading placeholder states
│   ├── data/
│   │   └── pharmaData.ts              # 13-country dataset, products, HTA bodies, and aggregation helpers
│   ├── types.ts                       # Shared TypeScript interfaces, types, and enums
│   ├── App.tsx                        # Main state orchestrator & application shell
│   ├── main.tsx                       # React DOM entry point
│   └── index.css                      # Global styles and Tailwind CSS imports
├── public/                            # Static assets and favicon
├── package.json                       # Scripts and project dependencies
├── tsconfig.json                      # TypeScript compiler configuration
├── vite.config.ts                     # Vite build and plugin configurations
└── metadata.json                      # AI Studio application metadata
```

---

## ⚡ Getting Started (Local Development)

### Prerequisites
* **Node.js**: `v18.0.0` or higher
* **npm**: `v9.0.0` or higher (or `pnpm` / `yarn`)

### Installation & Run

1. **Clone the repository or extract the ZIP file**:
   ```bash
   cd biopharma-commercial-intelligence
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the local development server**:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

4. **Verify TypeScript & Linting**:
   ```bash
   npm run lint
   ```

---

## 📦 Production Build & Deployment

To generate an optimized production build:

```bash
npm run build
```

This compiles all static assets into the `dist/` directory.

### Deploying for Free

* **Netlify**: Drag and drop the generated `dist/` folder into [Netlify Drop](https://app.netlify.com/drop).
* **Vercel**: Import the GitHub repository on [Vercel](https://vercel.com) with framework preset set to **Vite**.
* **GitHub Pages / Cloudflare Pages**: Point your deployment workflow to run `npm run build` and serve the `dist` output.

---

## 📄 License

This project is licensed under the **MIT License** — free to use, modify, and distribute for both commercial and personal applications.
