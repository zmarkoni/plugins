# Official guide — techniques and reasons

Condensed from https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices (read 2026-12-23). Paraphrased; short quotes in quotation marks. Re-check the page when in doubt.

## Contents
1. General principles
2. Examples
3. XML tags and long context
4. Role and system prompt
5. Output and format control
6. Tool use and actions
7. Thinking and reasoning
8. Agentic and long-horizon work
9. Iterating and testing

## 1. General principles
- Claude "responds well to clear, explicit instructions." If you want more than the minimum, ask for it.
- Explain motivation. Example: instead of "NEVER use ellipses", say the output goes to text-to-speech, which can't pronounce them. Claude "can generalize from the explanation."
- Treat Claude like "a brilliant but new employee who lacks context on your norms and workflows."
- Colleague test: show the prompt to someone with minimal context; if they'd be confused, Claude will be.
- Use numbered or bulleted steps when order or completeness matters.

## 2. Examples
- "One of the most reliable ways" to steer format, tone and structure.
- 3–5 examples; relevant, diverse; wrap in `<example>` / `<examples>`.
- For reasoning tasks show problem, method and answer.
- You can ask Claude to critique your examples or generate more.

## 3. XML tags and long context
- Separate instructions, context, examples and inputs with tags such as `<instructions>`, `<context>`, `<input>`.
- Keep names consistent; nest hierarchical content (`<documents>` → `<document index="n">` with `<source>` and `<document_content>`).
- 20k+ tokens: put the material near the top, the query at the end (up to ~30% better on complex multi-document inputs).
- Ask Claude to extract relevant quotes into `<quotes>` before answering.

## 4. Role and system prompt
- One role sentence in the system prompt changes tone and behavior.
- Put standing rules in the system prompt, not the first user message. Rules added to a system prompt mid-conversation apply only to new conversations on recent models.

## 5. Output and format control
- Recent models are more direct, more conversational and less verbose; they may skip summaries after tool use. If you want one, ask: "After completing a task that involves tool use, provide a quick summary of the work you've done."
- Say what to do, not what not to do: "Your response should be composed of smoothly flowing prose paragraphs" rather than "Do not use markdown."
- XML format indicators work: "write the prose sections in `<smoothly_flowing_prose_paragraphs>` tags".
- Match the prompt's style to the desired output; a markdown-heavy prompt pulls toward markdown.
- Strict anti-markdown blocks can suppress structure that's actually needed; use them only when the output must be plain.
- Default math is LaTeX; ask for plain text if needed.
- Prefill of the last assistant turn is no longer supported (400 on 4.6+). Use instructions, structured outputs, or tool enums.

## 6. Tool use and actions
- Verb choice decides action: "Change this function…" vs "Can you suggest…".
- Default-to-action block (proactive) or do-not-act-before-instructions block (conservative), depending on the product.
- Parallel calls: make independent calls in parallel, dependent ones sequentially; "Never use placeholders or guess missing parameters in tool calls."
- Soften aggressive tool language: "CRITICAL: You MUST use this tool when…" → "Use this tool when…". Drop "If in doubt, use [tool]"; give a targeted condition instead.
- Investigate before answering: never speculate about code or files not opened.
- Avoid over-engineering: only changes that are requested or clearly necessary; no speculative abstractions, no docstrings on untouched code.
- Don't hard-code to tests; if tests look wrong, tell the user.
- Subagents: define them clearly; tell the model to work directly on simple, sequential, single-file or shared-context work.

## 7. Thinking and reasoning
- Prefer general instructions ("think thoroughly") over prescriptive step lists.
- You can ask the model to reflect after tool results.
- If it thinks too much: thinking adds latency, use it only when it meaningfully helps; "When in doubt, respond directly." (On Fable 5.2 lower effort instead.)
- Self-check line ("Before you finish, verify your answer against [criteria]") helps some models — but remove it on Opus 5, where it causes over-verification.
- With thinking off: chain-of-thought with the answer in `<answer>` tags; on models with safety classifiers prefer adaptive thinking. Opus 4.5 with thinking off reacts to the word "think"; use "consider", "evaluate".
- Effort steers depth but doesn't guarantee a token count; `max_tokens` is the hard cap.

## 8. Agentic and long-horizon work
- Work incrementally, a few things at a time.
- First context window: set up tests (`tests.json`), scripts (`init.sh`), a todo list. Later windows: iterate. "It is unacceptable to remove or edit tests…"
- State: JSON for structured state, free text for progress notes, git for checkpoints. Be prescriptive about startup ("Review progress.txt, tests.json, and the git logs").
- Don't stop early over token budget; save progress before compaction.
- Confirm before actions that are hard to reverse, affect shared systems or are destructive; never bypass safety checks like `--no-verify`. Enforce must-hold approvals in code, not only in prompts.
- Clean up temporary files at the end.
- Research: define success criteria, verify across sources, track competing hypotheses and confidence, keep notes.
- Prompt chaining still helps when you need to inspect intermediate output: draft → review against criteria → refine.

## 9. Iterating and testing
- Run the existing prompt first; add text only for behaviors you actually observe.
- Change one thing at a time; measure quality, tokens and cost on your own evaluation cases.
- A technique that names a model was measured on that model; test before carrying it to another.
- To update prompts for a new model in Claude Code, the docs suggest: `/claude-api update my prompts for <model> using <model page URL>. Only fix behavior that I confirm.`
