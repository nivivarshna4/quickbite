# Software Configuration Management Plan (SCMP)
## QuickBite — Food Delivery Web App

### SCM #1 — Version Control
- Tool: Git + GitHub
- Repo: https://github.com/quickbite/web-app
- All source code, schemas, docs tracked with full commit history

### SCM #2 — Branching Strategy (Git Flow)
- main → Production-ready code
- develop → Integration branch
- feature/* → Per-feature branches (e.g. feature/cart, feature/payment)
- hotfix/* → Emergency production fixes

### SCM #3 — Change Control
- All changes via Pull Requests
- Minimum 1 peer review required
- CI checks must pass before merge
- PR template with description, testing notes, SCM impact

### SCM #4 — CI/CD Pipeline
- Tool: GitHub Actions
- Triggers: Push to main/develop, PRs
- Stages: Lint → Test → Build → Deploy

### SCM #5 — Build Management
- Tool: npm
- Reproducible builds via package.json
- Build artifacts versioned and tagged
- Docker-ready Dockerfile included

### SCM #6 — Release Management
- Semantic Versioning: MAJOR.MINOR.PATCH
- Current: v2.1.0
- Releases tagged on GitHub with auto-generated changelogs

### SCM #7 — Configuration Items (CIs)
- Source Code (React + Node.js)
- Database Schema (MongoDB)
- API Documentation (Postman Collection)
- Test Cases
- Build Scripts (GitHub Actions YAML)

### SCM #8 — Configuration Audit
- Weekly audit comparing deployed vs baseline
- GitHub diff and commit log used
- Audit log maintained in Admin Dashboard

### SCM #9 — Status Accounting
- GitHub Projects Kanban board
- Statuses: To Do → In Progress → Review → Done
- Visible in Order Tracking and Cart sidebar

### SCM #10 — Defect Tracking
- Tool: GitHub Issues
- Labels: bug, critical, enhancement, wontfix
- All bugs linked to fixing commits
- Example: Issue #42 — Payment gateway fix

### SCM #11 — Environment Management
- Dev: feature branches, local MongoDB
- Staging: develop branch, test database
- Production: main branch, live MongoDB Atlas
- Secrets managed via GitHub Secrets + .env files
