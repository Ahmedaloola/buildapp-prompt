# Batch One: Practical Implementation [shared | detailed | free] [A-K]

Six units implemented first, before any feature. Each unit: what it checks, its steps, what it tells the user in plain language, and its verification condition.

## 1. Environment doctor

- Checks: node and npm or pnpm and git versions, package-registry and build-service network, required accounts and keys or their absence for an alternative path, project-folder write permission and disk space, optional platform tools classified optional, never a stopping blocker.
- Steps: scripts/doctor.mjs collects ok/warn/fail states with a fix each, runs as the mandatory first step before generating or installing, proposes a web/cloud preview alternative on a core fail, and saves a non-sensitive summary in .skill-state/doctor.json with no personal paths or secrets.
- Tells the user: "Checked your device: everything is ready" or "One tool is missing; continue now with web preview and install it later."
- Verify: a device missing a tool exits with a clear code, cause, and alternative within 5 seconds and no damaged files.

## 2. Ready seed app

- Contains: a platform skeleton with home, navigation, settings, and detail screens, a short APP_CONTRACT.md, tokens.json, a loading/error/empty state container, env.example only with no real values.
- Steps: templates/seed-app/ is copied first, then the user's screen names and data applied instead of writing from zero; one run command opens a real welcome within seconds; interface separated from the src/data/ layer for provider switching.
- Tells the user: "Prepared a working first version with menus and settings; see it now and ask to change any screen or color."
- Verify: copying and running a new project with no compile errors and no blank screen, main screens visible on first run.

## 3. Secret-leak wall

- Checks: API key patterns, JWT tokens, private keys, connection strings containing passwords, .env and *.pem and *.key files and unencrypted signing files, and comments or logs where the AI wrote a real value.
- Steps: scripts/scan-secrets.mjs with patterns and banned names, checks before save and upload and after every generation, moves any found value to .env.local inside .gitignore leaving the template in .env.example, and bans reports or screenshots containing values.
- Tells the user: "Stopped the save because a secret key is visible; moved it to your device settings file so it never leaks."
- Verify: a matching fake key fails the check with a non-zero code naming file and line without printing the full key.

## 4. Closed-by-default permissions

- Contains: access templates where refusal is the default, separated guest, user reaching only their data, and admin if present; no public write policies and no admin keys in the interface; record-ownership checks before edit or delete.
- Steps: templates/security/ files with role comments, a refusal test per rule trying to read another user's record, no temporary bypass except explicit confirmation tagged DEV_ONLY, and client checks for admin-key calls.
- Tells the user: "Locked access by default; every user sees and edits only their own data."
- Verify: owner request succeeds, non-owner fails, anonymous is refused on protected paths.

## 5. Smoke tests

- Check: startup with no fatal errors, main-screen navigation and empty/loading states, a create/read/edit/delete cycle on isolated data, and network loss with a clear message, not a crash.
- Steps: tests/smoke/ with one command, automatic run after every batch and before calling a task complete, on failure confine the fix to the failing path's files and rerun, and save the last result and its time locally.
- Tells the user: "Tested your app's most important steps after the edit and they all work."
- Verify: a deliberate error in a main screen fails the suite within a set time and fixing it returns it to pass.

## 6. Sanitized failure bundle

- Contains: Skill version, model type, short operating system, failure step, cleaned error summary, relative file names, and last smoke state; excludes environment variables, full paths, private addresses, and sensitive messages.
- Steps: scripts/bundle-failure.mjs runs the secret cleaner mandatorily before output, one file tagged "secrets removed," a short preview and user approval before copying or sending, and an optional PATCH_PROPOSAL template.
- Tells the user: "Prepared a short fault report with no keys or personal data; send it to the project and we fix the cause for everyone."
- Verify: a session containing a fake key and a local path produces a bundle free of both while keeping the step and error code.
