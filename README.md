# PartnerRenew IQ - Turnkey Data Visualization, Whitespace Discovery, and Automated Action Agent

PartnerRenew IQ is an autonomous portfolio lifecycle management workspace built natively within the Microsoft 365 canvas container. It unifies fragmented reseller commercial workbooks into a centralized single-pane pipeline, executing predictive analytics and strategic account optimization directly across the enterprise environment.

## 🚀 Project Overview & Business Value
Managing cross-program software renewals introduces massive tracking friction for Microsoft partner account teams. Critical contract details frequently sit isolated across disjointed repositories—specifically active cloud subscription matrices inside local `HK CSP Renewals` sheets and long-term Registration Agreements within separate `All Agreements APAC HK` lines.

PartnerRenew IQ eliminates this administrative overhead by standardizing disconnected pipeline entries into a responsive, real-time dashboard. By replacing manual spreadsheet audits with automated multi-step orchestration, the platform prevents contract drops, reduces operational cycle lag, and proactively flags high-value expansion revenue.

---

## 🛠️ Core Architecture & Implementation Blueprints
The system architecture was executed systematically across 6 foundational deployment milestones optimized for the native M365 runtime container:

*   **Task 1 - Core App Shell, Unified Navigation and Routing:** Implemented a modern, responsive user interface shell using Fluent UI primitives, driving high-velocity sidebar routing between portfolio monitors and granular customer lists.
*   **Task 2 - Analytical Dashboard Interface and Key Performance KPIs:** Engineered a visual telemetry canvas displaying active pipeline volume statistics, contract expiration curves, and comprehensive renewal status ratios.
*   **Task 3 - Lifecycle Registry with Program View Overviews:** Built a standardized cross-program master data grid showcasing tenant data states. While automated filtering between CSP and RA agreements remains a strategic milestone for the production roadmap, the layout gives immediate visibility across both profiles.
*   **Task 4 - Asynchronous Renewal Detail Drawer:** Developed a slide-out drawer module that extracts deeper account metadata on demand (including active seat quantities, historic updates, and specific customer logs) without disrupting user viewport context.
*   **Task 5 - Environmental Polish, Accessible Themes and Global Design:** Fully optimized layout parameters to validate strict WCAG accessibility and stable high-contrast rendering across light and dark modes within Microsoft Teams.
*   **Task 6 - Structured Workbook Ingestion and Data Schema Binding:** Established straight file data binding to cleanly parse and map live customer records directly out of source SharePoint spreadsheets with precise schema alignment.

---

## 🧠 Microsoft Advanced Intelligence Track Integration
PartnerRenew IQ shifts beyond flat statistics by interfacing directly with Microsoft’s primary context and reasoning layers via the native Copilot sidecar panel interface:

### 1. Targeted Contextual Grounding via Work IQ & Web IQ
*   **Work IQ Ingestion:** The agent grounds its reasoning engine securely in your private data layers. When prompted mid-session, Copilot directly targets the underlying rows within your SharePoint-hosted Excel spreadsheets to instantly pull exact customer seat metrics and update histories.
*   **Web IQ Reference Layer:** The agent utilizes Web IQ to query public Microsoft licensing tier guidelines, feature roadmaps, and industry peer benchmarks, giving account managers the external intelligence required to position strategic migration plays.

### 2. Client Compliance & Enterprise Governance via Foundry IQ
Data visibility and privacy boundaries are strictly maintained through native Foundry IQ context hooks. The agent dynamically reads the user’s active Microsoft Entra ID privileges, ensuring that sensitive reseller pipelines, target margins, and confidential internal metrics are safely restricted to authorized account teams during a live prompt session.

### 3. Whitespace Discovery Analysis via Fabric IQ Analytics
The platform leverages Fabric IQ data-grid integrations to surface hidden revenue paths. By executing volume models across active contract rows, the agent automatically surfaces **whitespace opportunities**. If a client profile is found to be purchasing a fragmented stack of standalone security tools alongside standard productivity seats, the agent highlights this gap, prompting sales teams to pitch a consolidated, high-margin E5 or E5 Security suite upgrade.

### 4. Integrated One-Click Outlook Action Flow
To close the loop between data insights and team execution, the system establishes a native bridge into Microsoft Outlook. When a priority renewal milestone or whitespace target is highlighted, the agent builds a comprehensive cross-team summary brief. With one click, this payload maps directly into a pre-populated email template inside the user's native Outlook client—letting account directors assign action items instantly.

---

## 💻 Repository Structure & Contents
This repository contains the production code frameworks and deployment artifacts for PartnerRenew IQ:
*   `/Source`: The complete Power Apps canvas package (`.msapp`) ready for tenant import.
*   `/Templates`: Mock spreadsheet templates representing the normalized data schema requirements for the `HK CSP Renewals` and `All Agreements APAC HK` ingestion targets.
*   `/Assets`: High-resolution application layout renders, interface screenshots, and the official architecture visualization diagram.

---

## 🏁 Deployment & Installation
1.  **Import the Canvas App:** Download the `.msapp` file from the `/Source` directory and import it into your corporate Power Apps Studio environment.
2.  **Bind Your Workbooks:** Link the data table connectors directly to your designated SharePoint or OneDrive Excel sheet paths.
3.  **Publish to Teams:** Package the canvas wrapper natively as a Microsoft Teams app tab or pin it straight to your M365 workspace container for deployment.
