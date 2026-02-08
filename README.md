# AI Pattern Killer

Kill AI-isms in your content. A Claude Code / OpenClaw skill that maintains a living kill list of AI writing patterns and rewrites your content to sound human.

## Install

### Claude Code
```bash
git clone https://github.com/bpweber1/ai-pattern-killer.git ~/.claude/skills/ai-pattern-killer
```

### OpenClaw
```bash
git clone https://github.com/bpweber1/ai-pattern-killer.git ~/clawd/skills/ai-pattern-killer
```

## What It Does

1. **Detects** AI patterns in your content (vocabulary, structure, tone, formatting)
2. **Logs** patterns to a growing kill list (`patterns.md`)
3. **Rewrites** content to sound like a real person wrote it

## Files

- `SKILL.md` - Agent instructions (Claude reads this automatically)
- `patterns.md` - The living kill list (50+ patterns seeded, grows over time)

## Usage

Just ask Claude:
- "Review this post for AI patterns"
- "Rewrite this to kill the AI smell"
- "Add [pattern] to the kill list"

## License

MIT
