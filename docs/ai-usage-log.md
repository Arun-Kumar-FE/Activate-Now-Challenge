# AI usage log

Notable AI-assisted work on this project, and what was corrected along the way.

| Tool | Task | What the AI produced | What I reviewed / corrected |
|---|---|---|---|
| Claude | Planning | Architecture, DB schema, API contract, 5-day schedule | Chose the backend-first order and the requirement interpretations (`.com` email, one activation per student, PAN masking). |
| Claude | Backend scaffold | Spring Boot project, Flyway schema and seed, DTOs, services, controllers | Ran it myself in GitHub Codespaces and fixed what broke. |
| Claude | Align with Figma | Switched the fee widget to annual fee and interest rate (migration `V3`) | The first schema guessed total/paid/due before the design was shared. I supplied the Figma screenshot and the AI corrected the schema, DTO and UI. |
| Claude | Angular frontend | Dashboard, fee widget, activation modal with ticks and errors, validators | Compared the UI against the Figma and ran it in Codespaces. |
| Claude | Profile picture | Migration `V4` and the `public/avatars` setup | I supplied the image and checked it shows on the student card. |
| Claude | Docs | README, AGENTS.md, CLAUDE.md, `.cursor/rules` | Reviewed so the docs match the app as it runs. |
