# Content skills

Agent skills and commands for hooks, feed distribution, and content review.

## Layout

```text
SKILL.md                          storytelling-hooks
references/                       storytelling-hooks references
evals/                            storytelling-hooks evals
commands/audit-content.md         audit a draft or recent posts
skills/algorithm-distribution/    write posts optimized for feed distribution
```

## storytelling-hooks

Turns a user's real material into opening lines, headlines, subject lines, video hooks, and short stories. Story shapes come from the 80 templates in `references/hooks.md`. Packaging rules in `references/packaging.md` cover callout, credibility, curiosity, value and shock templates, long openings, and stacked visual hooks.

Install by placing this directory where the agent loads skills, for example `.cursor/skills/storytelling-hooks/` or `.claude/skills/storytelling-hooks/`. The skill file is the repo root `SKILL.md`.

## algorithm-distribution

Writes a finished post, carousel, thread, or script built to earn an early stop, dwell, saves, replies, or private shares. Read `skills/algorithm-distribution/SKILL.md`.

Install that folder as its own skill, for example `.cursor/skills/algorithm-distribution/`.

## audit-content

Reviews a draft or a batch of posts against the same distribution mechanics. It names the starved signal, flags habits that draw mutes or fast scroll-past, and rewrites the weakest openings.

Install `commands/audit-content.md` where the agent loads commands, for example `.cursor/commands/audit-content.md`. Install the `algorithm-distribution` skill in the same setup. The command reads `references/mechanics.md` and `references/audit-rubric.md` from that skill's folder, so the command alone is not enough.

## Sources

- Story templates: Chase Dimond, "80 Storytelling Hooks To Make People Stop Scrolling".
- Hook packaging: Thisath, "A Masterclass On Viral Hooks That Hijack People's Attention".
- Distribution mechanics: Vlad Svitanko, "How Algorithms Decide What Goes Viral".

All three are rewritten as generation and audit instructions. Example lines from those sources are not templates to paste into a user's piece. Figures in the distribution guide are planning heuristics, not measured results for a user's account.
