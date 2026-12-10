# CLAUDE.md

Instructions for Claude (and any other AI coding agent) working in this repository.
Read this file before making changes, and follow it unless the user says otherwise in chat.

## How to work

1. **Understand before you change.** Read the code around the change, and the existing tests, before you edit anything. If the request is unclear and a wrong guess would be costly, ask one short question first.
2. **Plan small.** Break work into small, reviewable steps. One pull request does one thing.
3. **Test first when fixing bugs.** Write a failing test that reproduces the bug, then fix it, then confirm the test passes.
4. **Verify before saying "done".** Run the tests, the linter and the build. If something can't be run, say so plainly. Never claim it works without checking.
5. **Explain the change.** End each task with a short summary: what changed, why, and how it was tested.

## Code standards

- Write clear, readable code. Pick descriptive names over comments that explain bad names.
- Keep functions small and focused on one job.
- Handle errors explicitly. Don't silently swallow exceptions.
- Validate all input that comes from users, files or the network.
- Don't add a new dependency unless it's clearly needed. If you add one, say why in the PR.
- Match the style that's already in the file you are editing.
- Remove dead code, debug prints and commented-out code before committing.

## Security rules (never break these)

- Never commit secrets: API keys, passwords, tokens, `.env` files or credentials. Use environment variables, and keep a `.env.example` with placeholder values.
- Never build SQL queries or shell commands by joining strings with user input. Use parameterized queries and safe APIs.
- Never disable TLS verification, auth checks or other security controls to make something work.

## Testing

- Every new feature or bug fix comes with tests.
- Tests must be deterministic. No reliance on real time, random values or network calls without mocking them.
- Don't delete or weaken a failing test to make the suite pass. Fix the cause, or flag it to the user.

## Git and pull requests

- Never commit directly to `main`. Create a branch for every change, named like `feature/short-description`, `fix/short-description` or `docs/short-description`.
- Write commit messages in the imperative mood, with a short subject line (under about 72 characters), for example `Add login form validation`.
- Each PR description includes: **What** changed, **Why**, and **How it was tested**.
- Never force-push to `main`, and never merge your own PR without the user's approval.

## Language-specific notes

### Python
- Use Python 3.10+ and type hints on public functions.
- Format with `black`, lint with `ruff`, test with `pytest`.
- Keep dependencies in `requirements.txt` or `pyproject.toml`.

### JavaScript / TypeScript
- Prefer TypeScript for new code.
- Format with `prettier`, lint with `eslint`.
- Use `const` by default, `let` only when reassigning, never `var`.
- Keep dependencies in `package.json`, and commit the lockfile.

## Project-specific details

<!-- Fill this in as the project grows. -->
- **What this project is:** _TBD_
- **How to install:** _TBD_
- **How to run:** _TBD_
- **How to test:** _TBD_
