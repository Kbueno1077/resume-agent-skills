# Resume repository

For job tailoring runs, use the **`tailor-resume`** skill:

- Read `.cursor/skills/tailor-resume/SKILL.md` (or invoke `/tailor-resume`)
- Treat `resume.md` as the single source of truth for facts
- Write per-job outputs under `jobs/<company-slug>/<role-slug>/`: `fit-report.md`, `tailored-resume.md`, and `change-summary.md`
- In `fit-report.md`, include `**Tier:**` and `**Verdict:**` under **Overall fit**.

Do not invent experience. Unsupported requirements belong in the fit report (**Do not add**), not the tailored resume.

## Cursor Cloud specific instructions

This is a Markdown content + Cursor skill repository. There is **no** package manager, build step, test suite, dev server, or long-running service — so there is nothing to install, lint, build, or `npm run`. The startup update script is intentionally a no-op. `node` and `python3` exist on the VM but are unused by this repo.

The "application" is the `tailor-resume` agent workflow, run by following `.cursor/skills/tailor-resume/SKILL.md`. To exercise it end-to-end for a job: read `resume.md`, classify the JD, then write `fit-report.md`, `tailored-resume.md`, and `change-summary.md` under `jobs/<company-slug>/<role-slug>/`.

Gotchas:

- Never modify `resume.md` on `main`; it is the single source of truth. Tailored output is a per-job *view*, not a second truth source.
- Keep JD terms absent from `resume.md` (e.g. tools not listed) in the fit report's **Do not add** section — they must never appear in `tailored-resume.md`.
- "Verification" here means a content/contract check, not a program run: confirm `fit-report.md` has `**Tier:**` and `**Verdict:**` plus the `Overall fit` / `Strong matches` / `Gaps` / `Do not add` sections.
