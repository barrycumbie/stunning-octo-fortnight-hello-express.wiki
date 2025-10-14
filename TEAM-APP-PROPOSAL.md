BLUF. PRODUCT & PROCESS .

Develop a framework for your TEAM’S DEV PROCESS, 
inclusive of technical & managerial aspects
Define and begin to scope your TEAM’S PRODUCT
Inclusive of KM & Value Chain Analysis, a measurable impact on a clear problem
A problem clearly stated is a problem half solved. 

 

INSTRUCTIONS

As a TEAM, use the following guidelines to define your PRODUCT & PROCESS

Team Name (and emoji mascot)
Rename REPO to TEAM NAME
Readme as entry point into PRODUCT
The GitHub REPO, for all of its glory, is non-linear with info scattered about
The README should serve as an entry point into important, immutable TEAM+PRODUCT artifacts
The README should include a PRODUCT overview replete with a USER STORY, MIN ACCEPTANCE CRITERIA, and start to sketch out the KM/Value Portion of this (how does this PRODUCT create a measurable difference & prevent repetitive, tedious tasks?) 
BLUF (what, who, value) + one primary metric.
One canonical User Story + Minimum Acceptance Criteria.
Link: Product Proposal, OpenAPI doc, Deploy URLs, Wiki, Project board.
The REPO should include
A “dual boot”
Source code in the root/ 
Documentation in the docs/ => GitHub pages
WIKI Artifacts 
TEAM. Members, links, bio 
2 line bio 
Complete a free ENNEAGRAM test and comment on how your type presents opportunities & challenges in a DEV TEAM 
https://enneagram-personality.com Links to an external site.
Additional “Type” interpretations: https://www.enneagraminstitute.com Links to an external site.
Alt. Any other type: learning style, MBTI 
Include Major and possibly career trajectory, e.g., coding, infrastructure, …
TEAM DEV PROCESS: Where are we? Where are we going? 
How your team works together including
Team building: have some fun working together
Team meetings & communication channels
Division of labor, assignment and ownership
Collaboration 
Conflict & Accountability 
Code Tasks from ISSUE to TESTED INTEGRATION
How to test & integrate CODE to production
GitHub settings: No push to main, Code Review required.
PRODUCT OVERVIEW
Either a singular product IDEA or a portfolio of smaller PRODUCTS
Links to issues for brainstorming ideas: screenshots, similar PRODUCTS, interfaces, good/bad examples. REQUIREMENT. At least seven related screenshots to guide PRODUCT development
GUIDELINES & RESOURCES
Singular pages for specific things like using Mongoose, CI/CD, …
MEETING NOTES & LOGS 
Maybe as Issues, referenced in one Wiki artifact? 
Meetings as an ISSUE?
DEMO Script
A placeholder, rehearsed at standup: from REPO to APP then through the code: front end, api/, backend, database, and back. 
GitHub Project & MILESTONES (& EPICS/Issues) 
Set up baseline MILESTONES 
start with course due dates
Then divide up into SPRINTS
Try out GitHub Projects and create a PRODUCT BACKLOG
ISSUES
Assignment: If there’s no issue, you didn’t do it. 
Possible labels: DEV PROCESS (not coding tasks), DEV, MEETINGS
EPICS: 5–8 User Stories with Acceptance Criteria
For AC, check out Gherkin 
DEV INFRASTRUCTURE
A Dev Branch => Render (staging) 
A Main (production) Branch => Render (first) then to Google Cloud
Issue branches tested then merged to Dev branch 
Extending the infrastructure?
A deep dive into a new thingy aside from the required tech stack 
ISSUES (labelled, assigned) 
In Milestones, Sprints (TODO), 
To branches to PRs to CODE REVIEWS
PRs: link Issue, include screenshot/video for UI changes
Include test evidence
To DEV branch to PRODUCTION
Internal or shared MongoDB
.env credentials shared securely 
Security & Privacy, Ethics
Auth strategy (JWT/), password policy, session expiry.
PII policy (minimize collection; allow pseudonyms); data retention & backups.
Threat sketch: top 3 risks + mitigations.
Accessibility (e.g., a11y checklist: abels, focus, contrast)
Brief ethical considerations (bias, misuse, data consent)
System Design
High-level diagram (boxes/arrows): web ↔ api ↔ db ↔ third-party.
API surface: table of endpoints (verb, path, brief purpose) + link to /api/openapi.yaml.
AI gen diagrams? 
TECH STACK / APP REQs.
SPA, MVC, Restful API
authN, authO, crud, 
product: solve some problem (connect to KM)
e.g., eliminate a repetitive task or turn tacit → explicit knowledge (show the measurable before/after).
Server health (200) and API Checks, /healthz
OpenAPI at /api/docs (Swagger UI) generated from openapi.yaml or decorators.
extend infrastructure: email, text, web hooks, 3rd party API, mobile interface features (location, shake, swipe, camera…) 
Mature Node codebase: routes, models
CI/CD deploy on IaaS (g/cloud) to subdomain, (e.g., /github/workflows/ci.yml)
process: document, gh, issues, wiki, PROJECT
 

PRODUCT RUBRIC BREAKDOWN
Technical correctness & testing (30)
Product thinking & requirements quality (20)
GitHub workflow & team process (20)
Security/privacy/a11y (10)
Documentation & demo quality (20)