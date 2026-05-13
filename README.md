# paper-writing-skill

A drop-in writing skill for Claude Code, the Anthropic Agent SDK, and other LLM coding agents — turns *"write the X section"* into a four-stage workflow grounded in the target venue's cohort conventions. Designed for empirical papers targeting ACL, NAACL, EMNLP, ICLR, ICML, NeurIPS, and AAAI.

## What's inside

```
Skills/
└── paper-writing/
    ├── SKILL.md                 # Hub: when to use, pipeline, cohort research, conflict rules, pitfalls
    ├── README.md                # Detailed skill docs (start here for a deeper read)
    └── references/
        ├── workflow.md          # Pipeline stages, writing order, why intro-twice
        ├── style.md             # Cross-section style
        ├── compression.md       # 7 compression operations
        ├── sections/            # Per-section three-piece guides (intro, method, experiments, ...)
        └── cohort-example/      # Worked example: memory-systems cohort distillation (format reference only)
```

See [`Skills/paper-writing/README.md`](Skills/paper-writing/README.md) for the full design rationale, sources distilled (Widom, Shwartz, SNL-UCSB, Pengsida), and conflict-resolution rules.

## Install

### Claude Code

```bash
git clone https://github.com/YurainSoon/paper-writing-skill.git
cp -r paper-writing-skill/Skills/paper-writing ~/.claude/skills/
# or, per-project:
cp -r paper-writing-skill/Skills/paper-writing <your-project>/.claude/skills/
```

The skill triggers on prompts that mention writing or revising a paper section, or that name a target venue. You can also invoke it explicitly: *"use the paper-writing skill to draft the Method section."*

### Other agents (Agent SDK, Codex, Gemini, ...)

The skill is plain Markdown with no Claude-specific dependencies. Point your agent at `Skills/paper-writing/SKILL.md` as the entry file; it loads referenced sub-files on demand. The frontmatter `description:` is what triggers most skill-routing systems.

## License

[MIT](LICENSE).
