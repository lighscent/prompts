# Prompts

Collection of reusable prompts, organized by domain.

## Structure

```text
prompts/
├── README.md
└── testing/
    └── test-engineer.md
```

## Index

| Folder | File | Role |
|--------|------|------|
| `testing/` | [`test-engineer.md`](testing/test-engineer.md) | Senior test engineer: reliable test coverage, offline, no regressions |

## Conventions

- One folder per domain, lowercase `kebab-case`: `testing/`, `review/`, `documentation/`…
- One prompt = one `.md` file stored in its domain folder; the name describes the role.
- Variables to replace in double braces: `{{PROJECT_NAME}}`, `{{STACK}}`, `{{TEST_COMMAND}}`…
- Numbered sections (`## 1.`, `## 2.`…) for a stable flow.
- The prompt stays self-sufficient: context, rules, deliverables, verification.

## Usage

1. Open the prompt you want and copy its content.
2. Replace the `{{...}}` variables with the project values (or let the agent infer them if the prompt allows it).
3. Paste the result into the agent.

## Adding a prompt

1. Create the domain folder if it doesn't exist.
2. Drop the `.md` file in it and add it to the table above.

## License

[MIT](LICENSE) © 2026 xl1te
