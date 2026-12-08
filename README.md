# Activate Now

Full-stack "Activate Now" flow: Angular dashboard + activation modal, Spring Boot REST API, MySQL.

**Status:** working. Backend, database and frontend run together in GitHub Codespaces, and the full flow
(dashboard → Activate Now → validation → submit → dashboard shows "Activated") works end to end.
Automated tests are not included in this submission.

## Prerequisites

- Java 21, Maven 3.9+
- MySQL 8 reachable on `localhost:3306` (Docker optional)
- Node 20.19+ or 22 (for the frontend)

## Run

### 1. Database

Either `docker compose up -d mysql`, or on a local MySQL create the database and user once:

```sql
CREATE DATABASE activate_now;
CREATE USER 'activate'@'localhost' IDENTIFIED BY 'activate';
GRANT ALL ON activate_now.* TO 'activate'@'localhost';
```

### 2. Backend (port 8080)

```bash
cd backend
SPRING_PROFILES_ACTIVE=dev mvn spring-boot:run
```

Flyway migrates and seeds one student on startup. Check `curl localhost:8080/api/v1/dashboard` and open
`http://localhost:8080/swagger-ui.html`.

### 3. Frontend (port 4200)

```bash
cd frontend
npm install
npm start
```

Open `http://localhost:4200`. `ng serve` proxies `/api` to `localhost:8080` (`frontend/proxy.conf.json`), so run the
backend first. Use a phone-sized viewport (the layout is mobile-first and capped at 480px wide).

Re-run the flow after activating: `curl -X DELETE localhost:8080/api/v1/dev/activations/1` (dev profile only), then refresh.

### Running in GitHub Codespaces

Start MySQL with `docker compose up -d mysql`, then run the backend and frontend in separate terminals as above.
For the frontend use `npx ng serve --host 0.0.0.0 --allowed-hosts .app.github.dev`, then open port 4200 from the
**Ports** tab. The frontend proxies `/api` to the backend inside the Codespace, so only 4200 needs to be opened.

## The flow

1. Dashboard loads from `GET /api/v1/dashboard`: school, student, fee widget (annual fee, interest rate), status.
2. **Activate Now** opens the modal: Phone, PAN Card Number, Name as in PAN Card, Email.
3. Each valid field shows a green tick; invalid fields show an error message. Submitting with errors shows them all
   and does not call the API. Server-side 400s are mapped back onto the same fields.
4. **Activate Now** posts to `POST /api/v1/activations`. On success the modal closes, a success message appears and
   the widget button reads **Activated** (disabled).
5. **Cancel** (or the X, Esc, or a click outside) closes the modal and returns to the dashboard unchanged. The
   dashboard re-reads its status from the API after either action.

## API contract

See [docs/api.md](docs/api.md). Summary:

| Method | Path | Purpose |
|---|---|---|
| GET | `/api/v1/dashboard?studentId=1` | School, student, fee widget, `activationStatus` |
| POST | `/api/v1/activations` | Submit activation (201 / 400 / 404 / 409) |
| GET | `/api/v1/activations/{studentId}` | Activation status |
| DELETE | `/api/v1/dev/activations/{studentId}` | Dev-only reset |

Validation (enforced on both client and server):

- Phone: `+91` followed by 10 digits
- Email: valid format ending in `.com`
- PAN: 5 capital letters, 4 digits, 1 capital letter (e.g. `ABCDE1234F`)
- Name as in PAN card: required, max 100 characters

## Database schema

Managed by Flyway (`backend/src/main/resources/db/migration`): V1 schema, V2 seed, V3 fee widget fields,
V4 student profile picture.

```
schools(id PK, name, logo_url)
students(id PK, full_name, grade, avatar_url, school_id FK -> schools)
fee_summaries(id PK, student_id FK UNIQUE, annual_fee, interest_rate, currency,
              total_amount, paid_amount, due_amount, due_date)   -- last four unused by the UI
activations(id PK, student_id FK UNIQUE, full_name, phone, email, pan, status, created_at)
```

`UNIQUE(student_id)` on `activations` allows one activation per student and makes concurrent submits safe.

## Design decisions

- No login in the brief, so the app uses the seeded student (id 1, "Jessica John Jones", "FS1 Acacia").
- Phone: the design shows `+91 8329-23039`. Spaces and hyphens are accepted for display and stripped before
  validating and sending; the rule remains `+91` plus 10 digits.
- Email must end in `.com`, as specified; stricter than real-world email rules.
- PAN and the name on the PAN card are upper-cased as you type.
- The student photo and school logo come from `avatar_url` / `logo_url`. The seeded student's photo is stored as
  `/avatars/student-1.jpg` (migration `V4`) and served by the Angular app from `frontend/public/avatars/`. With no
  URL set, the UI shows initials and a plain circle.
- PAN is never logged and is returned masked (`ABCDE****F`). It is stored unencrypted at rest in this assessment
  build; production would encrypt it.
- Colours and sizes in `frontend/src/styles/_tokens.scss` and the component styles were estimated from a screenshot
  of the Figma, not extracted from it, so small visual differences are possible.

## Repo layout and agent files

`AGENTS.md` (canonical instructions), `CLAUDE.md`, `.cursor/rules/`. See `AGENTS.md` for structure, commands and
conventions.

## How I used agentic tools

**Tools:** Claude (chat and agentic coding session) for planning, scaffolding and code; GitHub Codespaces for
running and fixing the app.

**What I delegated to the AI**
- The plan: architecture, DB schema, API contract and a 5-day schedule.
- Boilerplate: Spring Boot layers (entities, repositories, DTOs, services, controllers, exception handler),
  Flyway migrations, Angular project config, components and SCSS.
- Docs: README, `docs/api.md`, and the agent instruction files (`AGENTS.md`, `CLAUDE.md`, `.cursor/rules`).

**What I did myself**
- Chose the stack and my reading of the requirements (`.com`-only email, `+91` plus 10 digits, one activation per
  student, PAN masked in responses).
- Supplied the Figma design and checked the UI against it.
- Ran the app, reviewed the code and fixed what broke while getting it running in Codespaces.

**Where the AI needed correcting**
1. It first guessed the dashboard's fee fields (total, paid, due) before seeing the design. The Figma showed an
   annual fee and an interest rate, so the schema, DTO and UI were changed (migration `V3`).
2. It flagged that storing `created_at` as `TIMESTAMP` could fail Hibernate's schema validation and changed it to
   `DATETIME(6)`.

**Workflow:** spec first (plan, schema, API contract), then backend, then frontend, then docs. The agent
instruction files give any AI tool the same structure, commands and conventions. Notes on AI-assisted work are in
[docs/ai-usage-log.md](docs/ai-usage-log.md).
