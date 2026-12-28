---
name: audit-content
description: Audit a draft or recent posts against feed distribution mechanics, name the starved signal and any negative-weight habit, and rewrite the weakest openings.
---

# Audit content

Audit the user's content against the distribution mechanics and the audit rubric that ship with the `algorithm-distribution` skill.

Read both files before scoring. Find them from the skill, not from a fixed repo path:

1. Locate the installed `algorithm-distribution` skill. Its `SKILL.md` sits in the skill folder. The files are `references/mechanics.md` and `references/audit-rubric.md` inside that same folder.
2. If the skill is not installed, look for those two files next to a `SKILL.md` whose frontmatter `name` is `algorithm-distribution`. Common places are `.cursor/skills/algorithm-distribution/`, `.claude/skills/algorithm-distribution/`, `.agents/skills/algorithm-distribution/`, and `skills/algorithm-distribution/` in this repository.
3. If the files are still missing, stop and say the `algorithm-distribution` skill has to be installed with its `references/` folder. Do not audit from memory.

## What to audit

Use the content the user included with the command: a draft, a published post, a carousel, a video script, or a batch of recent posts.

If they included nothing, ask for the posts. Do not invent a sample.

If they included analytics, use those numbers. If they did not, score the structure and say the audit cannot see velocity, saves, or negative feedback.

Default batch size is the posts they provide. If they say "my last 10 posts" and paste fewer, audit what they pasted and say how many you saw.

## What to return

Follow the output layout in the audit rubric.

1. Name the signal the set is starving.
2. Name the habit triggering silent negative weight, or say none was found.
3. Score each piece on the ten mechanics: strong, weak, risk, or unknown.
4. Rewrite the three weakest openings so frame 1 can clear the early test. If there are fewer than three pieces, rewrite every weak opening.
5. Run the four pre-publish checks on any rewrite.

Keep every fact the user provided. Do not add metrics, quotes, or results. Put a missing fact in `[brackets]` and ask for it.

Reply in the language the user writes in.

This command reviews and rewrites openings. If the user wants a new piece written from scratch, use the `algorithm-distribution` skill.
