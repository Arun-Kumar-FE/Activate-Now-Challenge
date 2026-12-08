# CLAUDE.md

Read `AGENTS.md` first. It holds the project structure, commands, conventions, validation rules and definition of done.

## Project in one line

Angular 20 dashboard + "Activate Now" modal (phone, PAN, name as in PAN, email) on a Spring Boot 3 / Java 21 API
and MySQL. All data comes from the API and DB. The app runs end to end, including in GitHub Codespaces.

## Claude-specific notes

- Prefer small, reviewable diffs.
- There is no automated test suite. Verify by building (`mvn -DskipTests package` in `backend/`,
  `npm run build` in `frontend/`) and running the flow in the browser.
- Schema changes go in a new Flyway migration (next is `V5`); never edit an applied one.
- If the Figma fields differ from the DTOs or `docs/api.md`, change the contract (DTO, migration, docs) first,
  then the UI.
- Keep client and server validation identical (rules are in `AGENTS.md`). Never log or return an unmasked PAN.
- Do not hardcode student, school or fee data outside Flyway seed files.
- Update `README.md` and `docs/api.md` when the API or schema changes.
- Record notable prompts and corrections in `docs/ai-usage-log.md`.
