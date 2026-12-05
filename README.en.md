# human-tone-zh

Write Chinese that sounds like a person. Cut the hedging, drop the AI flavor, and afterwards check whether the text still reads like something a human wrote.

Author: human-writing-Chinese · License: MIT

## What it fixes

- Reports that read like a model wrote them: even sentence lengths, definitions everywhere, a lofty line closing every paragraph.
- Sentences that state something and then explain it again, so the text gets thinner the longer it runs.
- The question of whether a Chinese text was written by a person or by a model.

## What's inside

| File | What it covers |
| --- | --- |
| `SKILL.md` | When to use it, three ground rules, paragraph and sentence patterns, a self-check list, how to judge a text |
| `references/writing-rules.md` | 17 writing rules, line-by-line editing notes, tone learned from sample reports |
| `references/before-after.md` | 15 before/after rewrites with the reason for each change |
| `references/sample.md` | A complete ~1000-character sample essay, with digressions left in |
| `references/ai-detection.md` | 10 checks, 4 real cases, and 2 cases I judged wrong |

## Install

Drop the folder into your agent's skills directory and keep `SKILL.md` and `references/` together:

| Host | Path |
| --- | --- |
| Claude Code | `~/.claude/skills/human-tone-zh/` |
| DeepSeek Harness | `~/.dsh/skills/human-tone-zh/` |

The folder name has to match the `name` field in `SKILL.md`, or the agent will not pick it up.

## Usage

- Writing: pass the genre, word count, format requirements and source material. It will ask for whatever is missing.
- Editing: send a draft and say "rewrite with human-tone-zh".
- Review: send a text and ask whether it was written by AI.

## A rewrite

Before:

> These two things are what I most wanted to figure out. The confidence built on scores is unstable, and it took me two years to see that clearly.

After:

> I wanted to figure out what those years of exam prep and the gaokao left in me, and how I see myself now. Now I actually have figured it out.

Two problems in the original: it packs the content into "two things" before judging it, like an outline; and it ends on a quotable line. The rewrite says what the writer wanted to understand first, then lands on a result.

## Origin

The rules came out of a one-on-one editing process: seventeen rounds of requirements, a dozen line-by-line comparisons, and four judgments on whether a text was AI-written. Two of those judgments were wrong, and the mistakes are documented too.

## Contributing

Issues with new cases are welcome. Write each case as three lines: original, rewrite, reason. Do not send only the rewrite.

## License

MIT, see `LICENSE`.
