LLM Agent Personas & Prompts

A curated, extensible collection of LLM agent personas, role-based prompts, and instruction sets designed for use with AI-based tools.

This repository helps engineers, reviewers, and researchers adopt consistent, high-quality personas across workflows such as PR reviews, development assistance, research, and documentation.

## Purpose

Modern engineering teams rely heavily on AI agents, but personas and prompts often become scattered across tools, private notes, browser extensions, or internal docs.

This repository provides:

- A single source of truth for agent instructions
- Clean, versioned, maintainable prompts
- A standardized structure for every persona
- Easy integration with AI agents
- Reusable personas across roles and workflows

## Repository Structure

```text
llm-agent-personas/
├── pr-reviewer/
│   ├── pr-reviewer.md
│   └── README.md
├── developer/
│   ├── python-dev.md
│   ├── flask-dev.md
│   └── README.md
└── README.md   ← (this file)
```

Each folder contains:

- A primary prompt (role persona)
- Additional role-specific utilities
- Optional examples or command formats
- A folder-level README for context

## License

This repository is licensed under the MIT License. You’re free to use, modify, and integrate these prompts into internal or commercial workflows.

## Support & Ideas

If you’d like:

- A full set of personas for DevOps, SRE, or data engineering
- A “persona switchboard” prompt
- A global multi-agent YAML for Atlas
- An automated formatting workflow for prompt consistency

Just open an issue or request it.
