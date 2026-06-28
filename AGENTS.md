# Resume repository

For job tailoring runs, use the **`tailor-resume`** skill:

- Read `.cursor/skills/tailor-resume/SKILL.md` (or invoke `/tailor-resume`)
- Treat `resume.md` as the single source of truth for facts
- Write per-job outputs under `jobs/<company-slug>/<role-slug>/`: `fit-report.md`, `tailored-resume.md`, and `change-summary.md`
- In `fit-report.md`, include `**Tier:**` and `**Verdict:**` under **Overall fit**.

Do not invent experience. Unsupported requirements belong in the fit report (**Do not add**), not the tailored resume.

## Cursor Cloud specific instructions

This is a **content-only repository**. There is no package manager, build system, test suite, lint config, or runnable server — so there are no dependencies to install and the startup update script is a no-op. The "product" is the `tailor-resume` skill workflow, not an application process.

- **"Running" the app = running the workflow.** A tailoring run reads `resume.md`, follows `.cursor/skills/tailor-resume/SKILL.md`, and writes three markdown files to `jobs/<company-slug>/<role-slug>/`: `fit-report.md`, `tailored-resume.md`, `change-summary.md`. There is no server to start.
- **Output contract to verify after a run** (see `.cursor/skills/tailor-resume/references/` for full schemas): `fit-report.md` must contain `**Tier:**` and `**Verdict:**` lines and the sections `## Overall fit`, `## Strong matches`, `## Gaps`, `## Do not add`; any JD skill absent from `resume.md` must appear only under **Do not add** and never in `tailored-resume.md`.
- **Never modify `resume.md`** as part of a tailoring run — it is the single source of truth. Tailored output is a per-role view of it.
- `jobs/<company>/<role>/` example outputs are example artifacts; new runs add new directories rather than editing existing ones.
