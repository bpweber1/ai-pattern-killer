# AI Pattern Killer

Kill AI-isms in your content. A living document that grows smarter with every piece you write.

## How It Works

Three-phase process using sub-agents:

### Phase 1: Detect
Scan content for AI patterns:
- **Vocabulary**: "delve", "landscape", "leverage", "harness", "tapestry", "multifaceted", "holistic", "synergy", "paradigm", "robust", "streamline", "cutting-edge", "game-changer", "dive into", "unpack", "at the end of the day", "it's worth noting", "in today's rapidly evolving"
- **Structure**: Every paragraph starting with a transition word, formulaic "3 reasons why" lists, identical sentence lengths, opening with a question then immediately answering it
- **Tone**: Overly enthusiastic ("exciting!", "amazing!", "incredible!"), corporate buzzword soup, hedging everything ("it's important to note that perhaps...")
- **Formatting**: Excessive em-dashes (---), bullet point overload where prose would work, headers for every 2 sentences
- **Giveaways**: "As an AI...", "I don't have personal experience but...", starting every response with "Great question!"

### Phase 2: Log
Append detected patterns to the pattern file:

```
File: ~/.config/kobe/ai-patterns.md
```

Each entry includes:
- The AI pattern found
- The original text
- A human-sounding replacement
- Date detected

### Phase 3: Rewrite
Apply all known patterns to rewrite content that sounds like a real person wrote it.

## Pattern File Structure

```markdown
# AI Pattern Kill List

## Vocabulary Kills
| AI Pattern | Replace With | Example |
|-----------|-------------|---------|
| "delve into" | "dig into" / "look at" / "break down" | - |
| "landscape" | "space" / "market" / "world" | - |
| "leverage" | "use" / "build on" | - |
| "It's worth noting" | [just say the thing] | - |

## Structure Kills
| Pattern | Fix |
|---------|-----|
| Question-then-answer opening | Start with a bold claim or story |
| 3-point listicle | Vary format: narrative, case study, single deep point |
| Every paragraph starts with transition | Mix: short declarative, mid-sentence start, fragment |

## Tone Kills
| Pattern | Fix |
|---------|-----|
| "Exciting" / "Amazing" | Be specific about WHY it matters |
| Corporate hedging | Take a stance. Be direct. |
| Exclamation overload | One per piece, max. Earn it. |
```

## Usage

### Scan content before publishing
```
Review this LinkedIn post for AI patterns. Check against ~/.config/kobe/ai-patterns.md and flag anything that sounds like AI wrote it. Suggest human-sounding replacements.
```

### Add new patterns as you spot them
```
Add this AI pattern to the kill list: [pattern]. Human replacement: [replacement].
```

### Rewrite content
```
Rewrite this content killing all AI patterns. Make it sound like Brad wrote it - direct, no fluff, real talk.
```

## Brad's Voice Profile
- Direct and structured
- No em-dashes (CRITICAL - Brad hates these)
- Factual over hype
- Step-by-step when explaining
- Conversational but professional
- Takes stances, doesn't hedge
- Uses real examples over abstract claims

## Integration
Works with: copywriting, copy-editing, social-content, email-sequence skills
Run this AFTER drafting, BEFORE publishing.
