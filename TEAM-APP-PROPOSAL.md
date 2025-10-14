# 🧭 BLUF: PRODUCT & PROCESS

> **Bottom Line Up Front (BLUF):**  
> Develop a framework for your **TEAM’S DEVELOPMENT PROCESS**, inclusive of both technical and managerial aspects.  
> Define and begin to scope your **TEAM’S PRODUCT**, incorporating Knowledge Management (KM) and Value Chain Analysis to show a **measurable impact** on a clear problem.  
> 
> _“A problem clearly stated is a problem half solved.”_

---

## 📝 INSTRUCTIONS

As a **TEAM**, use the following guidelines to define your **PRODUCT & PROCESS.**

---

### 🧑‍🤝‍🧑 TEAM

**Team Name & Emoji Mascot**  
- Rename your GitHub repository to your **Team Name**  
- The **README.md** serves as the **entry point** into your PRODUCT

**README Requirements**
- The GitHub repo is inherently non-linear — info is scattered.
- Your **README** should serve as the **entry point** into important, immutable **TEAM + PRODUCT** artifacts.
- Include:
  - Product overview with:
    - **BLUF**: What, Who, Value (+ one primary metric)
    - **One canonical User Story**
    - **Minimum Acceptance Criteria**
  - Start to sketch the **KM / Value Portion**
    - How does this product create measurable difference?
    - How does it prevent repetitive, tedious tasks?
  - **Links:**
    - Product Proposal  
    - OpenAPI doc  
    - Deployment URLs  
    - Wiki  
    - Project Board  

---


**Dual Boot Design**
- Source Code → `/root`
- Documentation → `/docs` (GitHub Pages)
- Wiki → Reference & Knowledge Artifacts

---

### 👥 TEAM ARTIFACTS

| Member | Bio (2 lines) | Personality Type | Major / Career Path |
|:--------|:--------------|:-----------------|:--------------------|
| Name | Short bio here | Enneagram / MBTI | Example: Coding, Infrastructure, Data Science |

**Personality / Type Tests:**
- [Free Enneagram Test](https://enneagram-personality.com)
- [Enneagram Institute](https://www.enneagraminstitute.com)
- OR other type models (Learning Style, MBTI, etc.)

Include reflections:  
> How does your type present **opportunities & challenges** in a dev team?

---

### ⚙️ TEAM DEV PROCESS

**Guiding Questions**
- Where are we?  
- Where are we going?  
- How do we work together?

**Include**
- Team building & collaboration
- Meetings & communication channels
- Division of labor, assignment, and ownership
- Conflict resolution & accountability
- Task pipeline: _Issue → Test → Integration_

**GitHub Settings**
- Protect `main` branch
- Require code review before merge

---

### 💡 PRODUCT OVERVIEW

**Define:**
- Either a singular product idea or a **portfolio** of smaller products.

**Include:**
- Links to issues brainstorming ideas
- Screenshots, examples, interfaces (good & bad)

**Requirement:**  
At least **seven related screenshots** to guide product development.

---

### 📚 GUIDELINES & RESOURCES

Create singular pages (in `docs/`) for topics such as:
- Using Mongoose
- CI/CD with GitHub Actions
- API Documentation (Swagger / OpenAPI)
- Deployment Guides

---

### 🧾 MEETING NOTES & LOGS

- Option A: Meeting notes as **Issues**, referenced in a Wiki index.
- Option B: Dedicated `docs/meetings.md`
- Label meeting-related Issues as `MEETING`

---

### 🎥 DEMO SCRIPT

A **rehearsed walkthrough**, presented at standup:
> From REPO → APP → CODE → DATABASE → BACK AGAIN

Cover:
- Frontend
- API
- Backend
- Database
- Integration checks

---

### 📆 PROJECT & MILESTONES

**Baseline Milestones:**  
Start with course due dates.  

Then define **Sprints**, and set up a **GitHub Project Board** with a **Product Backlog**.

---

### 🧱 ISSUES

**Rule:** If there’s no Issue, it didn’t happen.

**Recommended Labels**
- `DEV PROCESS`
- `DEV`
- `MEETINGS`

**Epics**
- 5–8 **User Stories** with **Acceptance Criteria**  
  - Consider Gherkin format for AC

---

### 🧩 DEV INFRASTRUCTURE

**Branch Model**
- `dev` → Render (Staging)
- `main` → Render (Production), then Google Cloud
- Feature branches → merge via PR into `dev`

**PR Requirements**
- Link Issue
- Include screenshot/video for UI changes
- Include test evidence

**Security & Privacy**
- `.env` credentials stored securely
- Shared via encrypted channel
- Consider:
  - Auth strategy (JWT, session expiry)
  - Password policy
  - PII minimization
  - Threat sketch (top 3 risks + mitigations)
  - Accessibility checklist (labels, focus, contrast)
  - Ethical considerations (bias, consent, misuse)

---

### 🧠 SYSTEM DESIGN

**Include:**
- High-level diagram (web ↔ api ↔ db ↔ 3rd-party)
- API Surface Table  
  | Verb | Path | Purpose |  
  |------|------|----------|  
  | GET  | /api/users | Fetch all users |  

- Link to `/api/openapi.yaml`
- Option: Auto-generate diagrams with AI tools

---

### 🧰 TECH STACK / APP REQUIREMENTS

**Your app must:**
- Be a **SPA**, follow **MVC**, and use a **RESTful API**
- Include:
  - Authentication & Authorization
  - CRUD operations
  - Solve a measurable problem  
    - e.g., eliminate a repetitive task  
    - or turn tacit → explicit knowledge

**Server Health**
- Endpoint `/healthz` → return 200 OK
- OpenAPI docs at `/api/docs` (Swagger UI)

**Infrastructure Extensions**
- Email / Text integrations
- Webhooks or 3rd-party APIs
- Optional mobile interface features (location, shake, swipe, camera…)

**CI/CD**
- Deploy on IaaS (Google Cloud or Render)
- GitHub Actions workflow at `/github/workflows/ci.yml`

---

## 🧮 PRODUCT RUBRIC BREAKDOWN

| Category | Points | Description |
|-----------|---------|-------------|
| **Technical correctness & testing** | 30 | Functionality, integration, test coverage |
| **Product thinking & requirements quality** | 20 | Problem clarity, user story depth |
| **GitHub workflow & team process** | 20 | Issues, commits, collaboration practices |
| **Security, privacy, & accessibility** | 10 | Ethical dev, secure data practices |
| **Documentation & demo quality** | 20 | Clarity, visuals, README, and presentation |

---


