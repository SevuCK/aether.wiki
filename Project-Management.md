# Project Management

## 1. Methodology & Team Setup
Given the highly security-sensitive nature of the **Aether** project—specifically the strict requirements for anonymity, metadata avoidance, and the integration of Tor Hidden Services—we have adopted an **Agile Unified Process (AUP)** approach. 

AUP is architecture-centric and risk-driven. In a project where a single IP leak defeats the entire purpose of the application, critical architectural risks (like the local Tor daemon bootstrapping and P2P handshake) must be addressed and validated early in the lifecycle, long before standard features (like GUI development) are finalized.

**Team Configuration:**
* **Size:** 3 members.
* **Structure:** Cross-functional. Every member is involved in architectural design, implementation, and quality assurance, ensuring no single point of knowledge failure and facilitating rigorous peer reviews (crucial for security).
* **Capacity:** Each member dedicates an average of 5 to 10 hours per week to the project.

## 2. Project Management Tooling
To ensure strict traceability between requirements, code, and deployments, the entire project lifecycle is managed within the **GitHub ecosystem**. This centralized approach reduces context switching and aligns with modern DevOps practices:
* **Version Control & Collaboration:** GitHub Repository (Trunk-based development / Feature branches with mandatory Pull Request reviews).
* **Task & Issue Tracking:** GitHub Projects (Kanban boards used to track Use Cases, technical debt, and bugs).
* **Documentation:** GitHub Wiki (for overarching concepts like Vision, Requirements, and Project Management) and in-repo Markdown files (for technical specifics like `ARCHITECTURE.md`).
* **CI/CD Pipeline:** GitHub Actions (automated execution of unit tests, security linters, and build processes upon every commit).

## 3. Milestone Plan
The project is divided into the four standard phases of the Unified Process. While the hard deadline for the academic submission is **April 12th, 2026**, our internal planning aggressively targets an early feature completion by **early/mid-March**. This leaves a significant buffer for final security audits and documentation refinement.

### Phase 1: Inception (Completed)
* **Focus:** Defining system boundaries, threat modeling, and requirements gathering.
* **Key Deliverables:** `Vision.md`, `Requirements-&-Use-Cases.md` (Personas, UC-01 to UC-12).
* **Milestone:** *Lifecycle Objectives (LCO)* – The project scope and core security constraints (zero metadata, pure P2P via Tor) are frozen.

### Phase 2: Elaboration (Completed / Ongoing)
* **Focus:** Mitigating the highest technical risks, specifically network architecture and continuous integration.
* **Key Deliverables:** Proof of Concept for the local Tor daemon integration, implementation of cryptographic handshakes, and setup of the GitHub Actions CI/CD pipeline.
* **Milestone:** *Lifecycle Architecture (LCA)* – The foundational P2P connection over Tor is validated. No IP leaks or unencrypted fallbacks are structurally possible.

### Phase 3: Construction (Current Phase - Target End: Early March)
* **Focus:** Iterative implementation of the remaining functional requirements (Text Messaging, Delivery ACKs, Voice Call integration).
* **Key Deliverables:** Fully functioning GUI, asynchronous message handling, secure encrypted backup export.
* **Milestone:** *Initial Operational Capability (IOC)* – A fully functional, feature-complete Beta version of Aether is ready for internal system testing.

### Phase 4: Transition (Target End: Mid-March)
* **Focus:** Quality assurance, system/security testing, and final documentation.
* **Key Deliverables:** Finalizing `ARCHITECTURE.md`, `TESTING.md`, and `OPERATIONS.md`. Executing comprehensive tests (Unit, Integration, Security).
* **Milestone:** *Product Release (PR)* – The software is finalized, leaving a one-month buffer until the formal academic submission on **April 12th** to address any unforeseen critical vulnerabilities or academic review feedback.

## 4. Estimated Cost Calculation (Development & Operations)

### 4.1 Development Costs
*Note: As this is an academic university project, no actual salaries are paid. The following calculation uses fictitious, standard industry rates for Junior Software Engineers to demonstrate economic awareness and project budgeting.*

* **Assumed Hourly Rate:** € 60.00 / hour (Junior Software Engineer).
* **Estimated Effort:** 3 team members working an average of 7.5 hours per week over an estimated active development period of 8 weeks.
* **Total Hours:** 3 members * 7.5 hours * 8 weeks = 180 hours.
* **Calculated Development Cost:** 180 hours * € 60.00 = **€ 10,800.00**.
* **Infrastructure during development:** € 0.00 (leveraging the free tiers of GitHub Actions and GitHub Projects).

### 4.2 Operating Costs (Operations / TCO)
This section highlights the primary economic advantage of Aether's decentralized architecture. 

Standard messaging applications (e.g., WhatsApp, Signal) require massive, centrally hosted server infrastructure (relays, databases, load balancers) to route messages, resulting in high monthly recurring costs. 

Because Aether strictly enforces a pure **Peer-to-Peer (P2P)** architecture and offloads all routing and NAT-traversal responsibilities to the **Tor Network** (via Hidden Services), our infrastructure requirements are virtually eliminated.

* **Server Hosting / Traffic Routing:** € 0.00 / month.
* **Database / Storage:** € 0.00 / month (all data is stored locally and symmetrically encrypted on the users' devices).
* **Total Cost of Ownership (TCO) for Operations:** Effectively **€ 0.00**. The only potential future costs would involve hosting a static landing page for software distribution (which can be hosted for free via GitHub Pages) or acquiring code-signing certificates to ensure download integrity.