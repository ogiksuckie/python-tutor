# Python Tutor (`python-tutor`)

> **v1.0.0** · A personal Python and data-engineering tutor that teaches from the learner's real codebase, runs daily micro-lessons with spaced review, maintains reusable topic-based lesson documents, and creates desensitized exercises.

## Features

- **Codebase-aware teaching:** Discover relevant Python scripts, project configuration, databases, and data files in the workspace or a user-specified source directory. Use the findings to adapt examples to the learner's stack.
- **Daily micro-lessons:** Follow a 12-week roadmap with four focused learning days and one weekly review day. Each lesson combines core Python concepts with practical data-engineering patterns.
- **Diagnosis before explanation:** Use short questions or code predictions to identify misconceptions, then explain the relevant execution model.
- **Reusable topic lessons:** Maintain comprehensive lesson documents in workspace-root `lessons/`. Each topic document can include a lesson plan, a desensitized case, and the learner's actual practice and Q&A. Write learner-facing materials in the learner's preferred language.
- **Spaced review:** Schedule active-recall reviews 1, 3, 7, 14, and 30 days apart. Retry missed or partially correct reviews the following day.
- **Three-tier exercises:** Create code-reading, realistic bug-hunt, and synthetic-data exercises in the sibling workspace-root `practice/` directory. Do not reveal full solutions before the learner attempts them.
- **Read-only production boundaries:** Inspect production code only for teaching examples. Never modify production files or write to production databases.
- **Persistent progress:** Keep the learner profile and dated session log in the workspace's hidden `.python-tutor/` directory. Keep lesson documents and practice files visible at the workspace root.

## Workspace Output Layout

```text
workspace/
├── .python-tutor/
│   ├── learner_profile.md
│   └── daily_log.md
├── lessons/                 # Reusable, topic-based teaching documents
└── practice/
    ├── dayN/                # Main-track practice
    └── extra-{topic}/       # Supplemental practice
```

Before creating practice files, inspect the existing `practice/` directory and follow its established naming conventions.

## Installation

- **Global:** Copy or symlink this directory into the agent's skills directory (for example, `~/.codex/skills/python-tutor`).
- **Workspace:** Place it under `.agents/skills/python-tutor/` if the host supports workspace-level skills.
- **Other skill-compatible hosts:** Import or install the directory using that host's documented process.

If the learner's production scripts are stored elsewhere, ask for their read-only path before using them as teaching material.

## Example Prompts

- "What should I learn today?"
- "Start Week 1 Day 1."
- "Explain this topic more deeply and give me three exercises."
- "Use a desensitized pattern from my project to explain `try...finally` and `LEFT JOIN`."
- "Review my answer and the output from my practice."
- "Explain directly; don't ask follow-up questions."

## License

MIT
