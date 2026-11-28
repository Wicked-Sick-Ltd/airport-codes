<!-- PORTFOLIO_STATE:START company=Wicked Sick hash=795900a0 last_sync=2026-11-28T20:52Z -->
## Portfolio context (auto-generated — do not edit between the markers)

Repo company: **Wicked Sick**. Full inventory at `wicked-repo-inventory/PORTFOLIO_STATE.md` (canonical in Notion → Engineering Inventory).

**Secrets:** API credentials live in 1Password (Wicked Sick account), never in committed files. Map env vars to `op://vault/item/field` references in a committed `.env.op` (paths only, no secret values) and run via `op run --env-file=.env.op -- <cmd>` so secrets exist only for that process. Don't hardcode keys or commit real values.

Portfolio lists are omitted because this repo is public. See the inventory for related repos.
<!-- PORTFOLIO_STATE:END -->


# Repository Guidelines

## Project Structure

A CSV containing 3 and 4 letter airport codes, their type, elevation and co-ordinates.  Note that cloudflare uses these to identify their locations.

- Key files: `airport-codes.csv`.

## Development and Validation

Run commands from the repository root unless the component documentation says otherwise. Configure local dependencies and test services before application tests.

- `git diff --check` — check whitespace in documentation and configuration changes.
- `python3 scripts/validate_airport_codes.py airport-codes.csv` — check the CSV header, field counts, and co-ordinates. The same check runs in GitHub Actions (`.github/workflows/validate-csv.yml`).

## Coding and Testing

Match the indentation and naming of neighboring files; avoid unrelated reformatting. Use the checks documented in the README and component directories; do not claim an automated suite exists without verifying it. Keep changes focused and follow existing test filenames. Add regression coverage for behavior changes, using isolated fixtures instead of live customer data. For documentation-only edits, verify commands, local links, and `git diff --check`.

## Working Agreement

Read `CONTRIBUTING.md` and `SECURITY.md` before contributing. Honor directory-specific agent instructions. Preserve existing local changes and use a separate branch or worktree when other work is in progress. Keep credentials, private datasets, and generated artifacts out of commits. Deployment, publishing, and live service changes require authorization for that environment.

Use concise commit subjects consistent with recent history (for example, `docs: clarify setup`). Pull requests should explain the change, link relevant issues, and record validation results and any skipped checks. Include screenshots when user-visible behavior changes.

## Licensing

MIT licensed; see [LICENSE](LICENSE). Preserve third-party notices.
