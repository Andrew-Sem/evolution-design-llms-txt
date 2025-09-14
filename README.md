# evolution-design-llms-txt

A set of `llms.txt` files with architectural best practices for LLM‑oriented systems. The materials are organized by size (small/medium/large) and evolve incrementally: each size has its own dedicated `llms.txt`.

Based on [Evolution Design](https://ed.evocomm.space/) architecture principles. See the [original project](https://github.com/evo-community/evolution-design) for the full framework.

## Why

To build high‑quality web applications with Specification‑Driven Development (SDD) and work effectively with AI‑coding agents, you need a single, clear, and practical rule set. The Evolution Design (ED) approach fits this need well, but it lacks a ready‑made, “standard” `llms.txt`. This repository fills that gap.

## What is llms.txt

`llms.txt` is a single file of principles, constraints, and best practices that an LLM agent reads and uses as the basis for architectural decisions in your project.

- Sets clear expectations for code and architecture.
- Makes agent behavior predictable and consistent.
- Speeds up onboarding and reduces “architectural noise”.

## Structure

```
small/
  llms.txt
```

`medium/` and `large/` variants are planned.

## How to use

1. Pick a size and take the corresponding `llms.txt`.
2. Place it in your project root, or add its raw link to team docs like `AGENTS.md`, `CLAUDE.md`, `OPENAI.md` so agents and teammates can reference it.
3. Attach it to your AI agent (e.g., Cursor, Claude, OpenAI Assistants) as persistent context/rules.
4. Adapt rules to your project when needed, keeping them short and verifiable.
5. Alternatively, point your agent directly to the raw file for example: `@https://raw.githubusercontent.com/Andrew-Sem/evolution-design-llms-txt/main/small/llms.txt`



## Choosing a size

- **small**: minimal, concise rule set. Good for prototypes, solo dev, small services.
- **medium**: stricter and more detailed set for product teams. [WIP]
- **large**: extended set for large systems and distributed teams. [WIP]

## Principles

- **Evolutionary**: improvements land in small, safe steps—no “big bangs”.
- **Pragmatic**: only what helps write and review code daily.
- **Single source**: one `llms.txt` as the canonical rule source.

## Roadmap

- Add `medium/llms.txt` and `large/llms.txt`.
- Examples for popular IDEs/agents integration.
- Test scenarios to validate agent compliance with rules.

## Contributing

PRs and discussions are welcome. Please describe the motivation and keep phrasing short, unambiguous, and verifiable.

## License

MIT License. See `LICENSE`.
