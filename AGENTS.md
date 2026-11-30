# Working agreement

- This is an evidence-bounded data and LLM service project. Each release is scoped and
  dated in `docs/`.
- Explain the data flow and failure mechanism before changing core behavior.
- Distinguish agent-run verification from the owner's own execution and understanding.
- Deliver a working vertical slice at each milestone. Do not build ahead of the agreed scope
  unless the owner explicitly requests autonomous implementation.
- Use synthetic or licensed public data. Never import private workplace incident logs.
- Pin dependencies, model revisions, prompts, corpus and evaluation versions.
- Never fabricate quality metrics, real users, uptime or operational experience.
- Do not commit, push, create a PR, deploy publicly or provision paid resources without
  explicit user authorization. Local setup and verification are in scope.
- Run `uv run --locked pytest -q` and `uv run --locked ruff check .` after code changes.
- Real model behavior needs a real inference experiment; mocked/unit tests do not prove it.
- Keep `.omx/`, `work/`, `runs/` and credentials out of Git. Publish reviewed evidence only.
