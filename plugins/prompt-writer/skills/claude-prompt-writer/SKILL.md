---
name: claude-prompt-writer
description: Writes a new prompt, or rewrites a user's rough draft into a professional one, following Anthropic's official Claude prompting best practices (platform.claude.com) and its Claude 5 model-specific notes. Use this whenever the user asks to write, draft, improve, clean up, "make more professional", review or audit a prompt, system prompt, agent instructions, subagent prompt, CLAUDE.md/AGENTS.md rule, skill body, or a prompt meant for another session — in any language (e.g. "napiši mi prompt", "prepravi ovaj prompt", "sredi mi ovaj tekst da bude prompt"), even if they don't say "best practices".
---

# Claude prompt writer

Turn an intent or a rough draft into a prompt that follows Anthropic's official guide. The guide is the authority; third-party prompting advice is not. When the two disagree (for example "few-shot examples don't work for agents"), follow the guide.

Sources this skill is built from, checked 2026-12-23:
- https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices
- The model pages linked from it, e.g. `prompting-claude-opus-5`, `prompting-claude-opus-5-6`, `prompting-claude-sonnet-5-6`, `prompting-claude-fable-5-2`, `prompting-claude-haiku-5-5` under the same path.

The docs change with each model release. If the target model is newer than what `references/claude-5-models.md` covers, fetch its page before writing, and say which page you read.

## Two modes

**Write from scratch** — the user describes what they want a prompt for.
**Rewrite** — the user gives a draft (often informal, often in another language) and wants it professional.

In both modes, first pin down three facts, because they change what a good prompt looks like:

1. **Where the prompt runs.** API system prompt, a user turn, a Claude Code `CLAUDE.md`/skill/subagent prompt, or a prompt pasted into another chat. Claude Code builds its own system prompt, so API-level blocks (effort, compaction, `display`) don't belong in a CLAUDE.md.
2. **Target model.** Default to the model the user is running now. Model notes differ: what helps Haiku 5.5 can hurt Opus 5.
3. **Task and reader.** What a successful output looks like, and who consumes it (a person, a program parsing JSON, another agent).

Infer these from context when you can. Ask only for what you can't infer and that would change the prompt; use one question with options, not a questionnaire.

## How to write it

Read `references/official-guide.md` for the full technique list with the reasons behind each. The core moves:

- **Be explicit about the outcome.** State the task, the expected output, and what "done" means. Ask for the extra effort you want ("include as many relevant features as possible") instead of hoping for it.
- **Give the why.** Replace bare rules with the reason ("the output is read by a text-to-speech engine, so avoid ellipses"). Claude generalizes from reasons; it only obeys rules.
- **Context like a new hire.** Assume a brilliant colleague who lacks your norms. Apply the colleague test: would someone with minimal context be confused?
- **Say what to do, not what to avoid.** "Write flowing prose paragraphs" beats "don't use markdown".
- **Calm language.** No CAPS, no "CRITICAL", no "You MUST", no "If in doubt, use X". Current models overtrigger on them. Write "Use this tool when …". Keep a firm word only where a mistake is costly, and give the reason next to it.
- **Structure with XML tags** when the prompt mixes instructions, context, examples and inputs: `<instructions>`, `<context>`, `<documents><document index="1">…`. Consistent names, nested where hierarchical.
- **Long inputs on top, question at the end.** For 20k+ token material, put documents first and the query last; ask for relevant quotes in `<quotes>` first.
- **Examples when format or tone matters.** 3–5, relevant, diverse, in `<example>` tags. For reasoning tasks, show problem → method → answer. Make them varied so Claude doesn't copy one surface pattern.
- **A short role line** when it helps ("You are a … specializing in …"). One sentence is enough.
- **Numbered steps only where order or completeness matters.** Otherwise prefer general guidance over a prescribed procedure; "think it through carefully" often beats a hand-written plan.
- **Action vs. suggestion.** "Change this function" gets changes; "can you suggest" gets suggestions. Pick the verb that matches the intent, or set a default block (`<default_to_action>` / `<do_not_act_before_instructions>`).
- **Agent prompts:** confirm before hard-to-reverse or shared-system actions, investigate before answering, parallel independent tool calls, set reasonable stopping points, clean up temp files. Give exceptions as "ask before deleting files", not "never delete files".
- **Format control:** match the prompt's own style to the output you want (a prompt full of bullet lists invites bullet lists); ask for brevity or detail explicitly.

Then apply the target model's notes from `references/claude-5-models.md` — what to add, what to remove. The removals matter as much as the additions: self-check and "double-check your answer" lines cause over-verification on Opus 5; token-budget lines raise cost on Fable 5.2; strict formatting bans over-apply on Sonnet 5.6.

## Rewriting a draft

- Keep the user's intent and every constraint they actually care about. Don't add scope, features, or rules they didn't ask for.
- Write the prompt in English by default, since prompts usually sit next to English code and docs; keep the draft's language when the prompt's reader needs it, the user asks for it, or their project instructions say so. Explain the changes in the language the user wrote in.
- Turn emphatic rules into reasoned ones. Turn negatives into positive instructions. Remove duplication and filler.
- Flag anything you had to guess (target model, output format) instead of silently deciding it.

## What to hand back

1. The finished prompt in one fenced code block, ready to paste.
2. A short list of the main changes and the guide principle behind each — so the user learns the pattern, not just gets the text. For a rewrite, 3–7 bullets; for a new prompt, 2–4.
3. Assumptions you made (target model, where it runs), if any.
4. One line on how to test it: run it on 3–5 realistic inputs, change one thing at a time, compare outputs.

Keep the explanation short; the prompt is the deliverable.
