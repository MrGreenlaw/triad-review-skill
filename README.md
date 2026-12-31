# Triad Review

A Claude skill that pressure-tests an idea before you spend time on it.

It reviews the idea from three separate viewpoints, and none of them is allowed to soften its argument for the others:

1. **The Pessimist** explains how it fails.
2. **The Analyst** searches the web for prior art, base rates, and real numbers.
3. **The Optimist** works out how much it matters if it succeeds.

It then cuts the idea down to its smallest useful version and gives one verdict: **PURSUE**, **SHELVE**, or **KILL**. The verdict comes with the question the decision hinges on and the cheapest test that would answer it.

## Install

**Claude Code**

```
git clone https://github.com/MrGreenlaw/triad-review-skill ~/.claude/skills/triad-review
```

**Claude apps**

Download this repository as a ZIP (Code > Download ZIP) and upload it as a skill in Claude's settings.

## Use

Describe your idea and ask something like:

- "Is this worth it?"
- "Poke holes in this."
- "Talk me out of this."

The Analyst step needs web search turned on.

## Files

- `SKILL.md`: the review itself
- `references/simplify-optimize.md`: background on the simplify and optimize steps, which draw on Elon Musk's five-step process and Tim Cook's approach to focus and inventory

This project is not affiliated with or endorsed by either of them, or by Anthropic.

## License

MIT
