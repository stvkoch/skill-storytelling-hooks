# storytelling-hooks

Agent skill for opening lines, headlines, subject lines, video hooks, and short stories.

The skill turns a user's real material into hooks. Story shapes come from the 80 templates in `references/hooks.md`. Packaging rules in `references/packaging.md` cover callout, credibility, curiosity, value and shock templates, long openings, and stacked visual hooks.

## Layout

```text
SKILL.md
references/
  packaging.md
  hooks.md
  story-craft.md
  frameworks.md
  story-mining.md
  examples.md
evals/
```

Install by placing this directory where the agent loads skills, for example `.cursor/skills/storytelling-hooks/` or `.claude/skills/storytelling-hooks/`.

## Sources

- Story templates: Chase Dimond, "80 Storytelling Hooks To Make People Stop Scrolling".
- Packaging rules: Thisath, "A Masterclass On Viral Hooks That Hijack People's Attention". Rewritten as generation instructions. The article's example lines are not templates to paste into a user's piece.
