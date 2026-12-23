# Claude 5 model notes — what to add, what to remove

From the official model pages under https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/ (read 2026-12-23). Paraphrased. Pages read: `prompting-claude-opus-5`, `prompting-claude-opus-5-6`, `prompting-claude-sonnet-5-6`, `prompting-claude-fable-5-2`, `prompting-claude-haiku-5-5`. Not read: Fable 5, Fable 5.1, Sonnet 5, Sonnet 5.5, Opus 5.5 — fetch them if the target is one of those.

Rule of thumb from every page: start from the existing prompt, add a fix only for a behavior you observe, one change at a time. Prompts for Claude Code (CLAUDE.md, skills) don't need the API-level settings below.

## Whole family
- More concise by default — except Opus 5, which runs long.
- Rules in the system prompt apply to new conversations; editing it mid-conversation can 400.
- Soften aggressive wording ("CRITICAL/MUST" → "Use … when …").

## Opus 5
- Remove: explicit verification steps ("include a final verification step", "use a subagent to verify", "double-check your answer") — causes over-verification.
- Remove: rules telling it not to think/reason (increases leaked `<thinking>` tags); use lower effort instead.
- Add: a conciseness instruction, plus a short reminder near the end of long system prompts. Lower effort does not fix verbosity.
- Add: length calibration for written deliverables, so files aren't padded.
- Add: scope line — deliver what was asked, stop short of extra actions.
- Add: delegation rules, e.g. "Do not delegate work you can finish yourself in a handful of tool calls."
- Progress updates: describe the cadence (say what you're about to do before the first tool call; lead the final message with the outcome).
- Review prompts: "only report high-severity issues" makes it report less; ask for everything, filter in a second pass.
- Ask for a short explanation rather than for the reasoning itself.

## Opus 5.6
- Keep 5.5 prompts; change only where a listed behavior shows up.
- Writing style: remove outdated rules like "drop grammar for brevity".
- Strict word limits: ask for about 70% of the limit.
- Calculations: ask it to work out steps before giving the number.
- Optional add-ons with costs: "Make visuals look better" (+15–40% output); "Do not set yourself a word, page or item target" (+25–35% length); plan-first sentence for progress updates (+~10%).
- Warnings from other agents: treat them as things to check, not rules.

## Sonnet 5.6
- Follows formatting rules very closely — review rules written for earlier models; a "minimize markdown" rule makes it almost never use lists. Remove list bans if you want lists.
- If citations vanish, remove the "no markup" rule or clarify it.
- Unrequested edits: add a "make the smallest change" paragraph.
- Final reports: add "mention every change you made" if needed (+20–25% length).
- Put rules in the system prompt, and state that they hold for the whole conversation.
- Removed tools: say not to call tools that are no longer available.

## Fable 5.2
- Remove: token-budget text (removing it lowered cost), "answer directly without deliberating", over-strict style rules, stale memory notes like "never retry", standing delegation lines.
- Approvals: name exactly what needs approval; list routine steps that don't. Write exceptions as "ask for approval before deleting files", not "never delete files". Broad approval lists make it hold back routine work.
- Turns end early: add a "finishing work" block (work through ordinary obstacles, leave deliberate blockers alone).
- Restructuring wanted: "You are the owner and long-term maintainer of this codebase, and its design is up to you." Omit when minimal change is wanted.
- Handoffs and reports: ask for self-contained messages written for a reader with little context.

## Haiku 5.5
- Existing Haiku 4.5 prompts mostly work unchanged, unless they ask for reasoning in the response — remove those.
- Search: give today's date; nudge it to search for things that may have changed; avoid blanket "search for everything".
- Long agent prompts at low effort stop early: add "Keep working until everything the user asked for is done."
- Coding: require a real check (tests, type-checker or build) before reporting done; a syntax-only check doesn't count.
- Chatbots: state that system-prompt rules hold for the whole conversation.
- When JSON output format is on with tools, say the format applies only to the final answer.
