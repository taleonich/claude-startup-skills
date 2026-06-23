# claude-startup-skills

A Claude Code plugin marketplace with founder skills.

**Plugin: `startup-toolkit`** — two skills:

- **`ideation`** — generate and evaluate startup/product ideas using Y Combinator
  frameworks (Jared Friedman's 7 recipes + 10 evaluation questions, plus the
  Airbnb/Coinbase/Stripe pattern lessons from Seibel & Caldwell). Use it to
  brainstorm, validate an idea you already have, find founder/market fit, or
  pressure-test an idea space.
- **`founders-playbook`** — an end-to-end operating guide for building an
  AI-native startup, stage by stage (Idea → MVP → Launch → Scale), based on
  Anthropic's *The Founder's Playbook*. It guides the next concrete step **and**
  actively flags wrong-way moves (premature scaling, false PMF, scope creep,
  confirmation bias, agentic tech debt, becoming the bottleneck).

## Install

```
/plugin marketplace add taleonich/claude-startup-skills
/plugin install startup-toolkit@claude-startup-skills
```

Then invoke a skill in chat, e.g. "brainstorm a startup idea" (triggers `ideation`)
or "help me figure out what stage my startup is in" (triggers `founders-playbook`),
or call them directly: `/ideation`, `/founders-playbook`.

## What's inside

```
.claude-plugin/marketplace.json        # marketplace manifest
plugins/startup-toolkit/
  .claude-plugin/plugin.json           # plugin manifest
  skills/ideation/SKILL.md
  skills/founders-playbook/SKILL.md
```

## License

MIT — see [LICENSE](LICENSE).
