# prompt-writer

A Claude Code plugin that writes a prompt from a description, or rewrites your rough draft into a professional one. It follows [Anthropic's official prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) and the notes for the specific Claude 5 model you are targeting.

## Install

```bash
/plugin marketplace add zmarkoni/plugins
/plugin install prompt-writer@zmarkoni-plugins
```

## Use

```text
/prompt-writer:claude-prompt-writer <what the prompt is for, or your draft>
```

Or just ask: "write me a prompt for…", "make this system prompt more professional". The skill can trigger without the explicit command, in any language. It also covers agent instructions, subagent prompts, `CLAUDE.md` rules and skill bodies.

## What you get back

1. The finished prompt in one code block, ready to paste.
2. A short list of the main changes and the principle behind each.
3. The assumptions it made, such as the target model.
4. One line on how to test the prompt.

The prompt is in English unless you ask for another language or its reader needs one.

## Limits

- The bundled notes paraphrase the official pages as read on 2026-12-23. The pages change with model releases.
- Model notes cover Opus 5, Opus 5.6, Sonnet 5.6, Fable 5.2 and Haiku 5.5. For another model, the skill tells Claude to fetch that model's page first, which needs web access.

## Layout

```text
plugins/prompt-writer/
├── .claude-plugin/plugin.json                # manifest
├── skills/claude-prompt-writer/
│   ├── SKILL.md                              # the workflow
│   └── references/
│       ├── official-guide.md                 # techniques and the reasons behind them
│       └── claude-5-models.md                # what to add or remove per model
└── evals/evals.json                          # scripted test scenarios
```

## License

MIT — see [LICENSE](../../LICENSE).
