# CVPilot

Tailors a one-page LaTeX resume to a job posting, using only facts in `db.json`. Python
standard library scripts plus a skill for Claude and Codex.

For any resume, job or candidate-database request, follow
`.claude/skills/cvpilot/SKILL.md`. This file covers working on the repo itself.

## Layout

- `db.json`: every candidate fact. Fields are documented in
  `.claude/skills/cvpilot/references/db-schema.md`.
- `base_template.tex`: LaTeX layout and style.
- `scripts/resume_workflow.py`: the `refresh-base` and `tailor-job` stages. The files
  without an extension in `scripts/` are wrappers.
- `scripts/config_db_server.py`: local editor for `db.json`, started by
  `scripts/config-db`.
- `output/`: generated PDFs, not tracked.

## Rules

- Never invent or inflate a claim, metric, skill, title or date. If it isn't in
  `db.json`, it doesn't go in a resume.
- `tailor-job` edits only its temporary worktree, never this checkout.
- Edit the skill in `.claude/skills/cvpilot/SKILL.md`. The `.agents/` one is a symlink to
  it, for Codex; never replace it with a copy. `references/db-schema.md` is a real copy
  in both folders, so change both together.
- The scripts use only the Python standard library. Keep it that way.
- The bundled `tectonic` is a macOS arm64 binary, so rendering fails on other systems.
- The repo is public. Never commit source documents, extra candidate databases or
  generated resumes.

## Checks

There are no tests or CI. After a change:

```bash
python3 -m py_compile scripts/*.py
python3 -m json.tool db.json > /dev/null
scripts/check-page-count --pdf output/<file>.pdf --max-pages 1 --json
```

## Commits

Conventional Commits: `fix(skill): ...`.
