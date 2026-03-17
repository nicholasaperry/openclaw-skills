# OpenClaw skills (model-only)

Centralized collection of ClawHub/OpenClaw agent skills. Use these with any compatible model (e.g. via prompt context or RAG) without running OpenClaw.

## Structure

- **`skills/`** — One directory per skill. Each skill has a `SKILL.md` and any assets/scripts it needs.

## Using with a model

Point your agent or prompt builder at this repo (or a clone). Load `skills/<name>/SKILL.md` when a task matches that skill’s description.

## Origin

Skills were installed from [ClawHub](https://clawhub.ai) into OpenClaw and then extracted here for standalone use.
