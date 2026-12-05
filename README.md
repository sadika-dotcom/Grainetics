# Grainetics: Agricultural Intelligence & Decision Support

**Aethermind 2026 National Innovation Challenge**  
**Track:** Agriculture (Agritech)  

## Project Overview

Grainetics is a Business-to-Government (B2G) and Business-to-Business (B2B) Agricultural Intelligence SaaS platform designed to strengthen food-supply resilience in Bangladesh. The platform transforms fragmented agricultural and market data into actionable insights, allowing institutions to evaluate potential risks, compare response strategies, and understand the financial implications of their decisions before taking action.

By combining decision-aware AutoML, financial digital twins, and historical crisis analysis, Grainetics bridges the gap between raw data and institutional action.

## Submission Deliverables

| Deliverable | Link |
| :--- | :--- |
| **Interactive Frontend Prototype** | [https://www.figma.com/make/55aGTYpLrYplsSzyPNDkOP/grainetics?p=f&t=7LkFkXg0NwoXRUM3-0&fullscreen=1] |
| **3-Minute Pitch Video** | [youtube.com/watch?v=KWhXnTm9084&feature=youtu.be] |
| **Pitch Deck / Lean Canvas** | [https://drive.google.com/drive/u/0/folders/18g6Oi0ZpnaUJDrs7-D3pmpFnM1VMZaKI] |

---

## System Architecture & Decision Logic

Grainetics operates on a modular architecture separating forecasting, simulation, and recommendation from agency review.

```text
[ Ingest ] -> [ Forecast ] -> [ Simulate ] -> [ Recommend ] -> [ Review ]
    |             |               |               |               |
 DAM Prices    AutoML        Digital Twin    Decision Matrix   Official Brief
 Weather       XGBoost       Cost Models     Redistribution    Authorized Action
 FPMU Stocks   LightGBM      Risk Scenarios  Import Options    System Logging
```

## Core Technical Modules

**Decision-Aware AutoML:** Forecast models are evaluated not just on statistical accuracy (MAE), but on their decision utility (e.g., minimizing procurement and shortage penalties).

**Financial Digital Twin:** A stress-testing engine that models procurement, regional redistribution, inventory, and import costs under explicit constraints (e.g., simulated 14-day import delays).

**Historical Crisis Replay:** Allows analysts to replay past market events and compare historical reactive policies against the AI's proactive recommendations.

## Frontend Interface Showcase

### 1. Landing Page

The entry point for institutional users, clearly defining the value proposition for market intelligence.

<img src="landing_page.png" alt="Landing Page" width="100%" />

### 2. National Overview Dashboard

The Command Center. Displays high-level metrics, price outlooks, confidence intervals, and market observations for key commodities like onions and rice.

<img src="overview1.png" alt="Overview 1" width="100%" />

<img src="overview2.png" alt="Overview 2" width="100%" />

### 3. Geospatial & Market Watch

Geospatial configuration and a real-time market watch table tracking price movements and alert statuses across different districts.

<img src="overview3.png" alt="Overview 3" width="100%" />

<img src="overview4.png" alt="Overview 4" width="100%" />

### 4. Financial Digital Twin (Scenario Planning)

Analysts use "What-If" controls to simulate disruptions. The system visually compares the financial impact of a Reactive Response versus Advance Procurement versus Regional Redistribution.

<img src="digitaltwin1.png" alt="Digital Twin 1" width="100%" />

<img src="digitaltwin2.png" alt="Digital Twin 2" width="100%" />

<img src="digitaltwin3.png" alt="Digital Twin 3" width="100%" />

### 5. Decision Matrix & Policy Engine

The final output. A regional supply ledger demonstrating how domestic transfers reduce the national deficit before resorting to imports, complete with an option to "Generate Official Brief."

<img src="decision_matrix.png" alt="Decision Matrix" width="100%" />

## Technical Stack & Integrations

| Layer | Technologies / Data Sources |
| :--- | :--- |
| Frontend | Figma (Round 1 Mockup), React/Next.js (Planned for Round 3) |
| Backend (Planned) | Python, FastAPI |
| Machine Learning | XGBoost, LightGBM, Scikit-learn (Rolling-origin validation) |
| Data Integrations | DAM (Dept. of Agricultural Marketing), FPMU, BBS, NASA POWER |

## AI Tools & APIs Disclosure

In accordance with the competition guidelines (Section 7.2), the following AI tools were used during the Round 1 design and documentation phase:

**UI/UX Generation:** AI-assisted layout tools (v0.dev / Figma AI)

**Documentation:** LLMs (ChatGPT / Claude) for technical drafting and PRD structuring.

**Note:** All backend, database, and production AI model code will be written from scratch during the Round 3 building phase, strictly after December 11 at 12:00 PM.

## The Team

- Sadika Sharif - Team Leader & UI/UX
- Meherab Hossain Shafin - Backend & ML Engineer
- Ariba Siddiqua - Business Strategy & Research

Built for the Aethermind 2026 National Innovation Challenge.
