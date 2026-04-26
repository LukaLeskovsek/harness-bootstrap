---
name: identity-brand
description: Use when the user says "/harness:identity-brand", "set up brand identity", "define my brand voice", "configure brand tone", or wants to create or update their brand identity for agent communication style.
---

# Harness Identity — Brand Profile

Interactive interview that generates your brand identity at `~/.harness/identity/brand.md`. This file defines how agents should communicate — tone, voice, writing style, and values — so their output sounds like your brand, not generic AI.

This is a standalone utility skill. It does NOT record to the skillflow via MCP.

## Prerequisites

None. This skill creates `~/.harness/identity/` if it doesn't exist.

## Context Loading

Before starting the interview, optionally load company context to ask smarter questions:

* Check if `~/.harness/identity/company.md` exists
* If it does, read it — use the industry, market, and mission context to inform your brand questions (e.g., a B2B enterprise company likely has a more formal voice than a consumer startup)
* If it doesn't exist, proceed without it — ask broader questions about brand voice

This is a UX affordance for smarter questions, not a data dependency. The output `brand.md` is independent of `company.md`.

## Check for Existing Identity

Check if `~/.harness/identity/brand.md` already exists.

**If it exists:**
1. Read the file
2. Show a brief summary of the current brand identity (2-3 key points)
3. Ask: "You already have a brand identity. Would you like to update it? The current file will be replaced."
4. If the user declines, exit cleanly: "Keeping your current brand identity. No changes made."
5. If the user confirms, proceed to the interview

**If it doesn't exist:**
- Create the `~/.harness/identity/` directory if needed (use Bash: `mkdir -p ~/.harness/identity/`)
- Proceed directly to the interview

## Interview Flow

Ask ONE question at a time. Wait for the user's response before asking the next question.

### Core Questions (always ask)

**Question 1: Tone & Voice**
"How would you describe your brand's voice? Think about where you sit on these spectrums: formal vs. casual, technical vs. accessible, authoritative vs. collaborative. If you had to describe the voice in one sentence, what would it be?"

If company context is loaded, tailor the question: "Based on your {industry} context, I'd guess your voice leans {direction}. Is that right, or is it different?"

**Question 2: Writing Style**
"What does good writing look like for your brand? Think about: short punchy sentences vs. detailed explanations, bullets vs. prose, how much jargon is OK, and how you address your audience."

**Question 3: Values**
"What values should come through in everything your brand communicates? What does the brand stand for — and what does it explicitly avoid?"

### Optional Depth Questions

**Question 4: Examples**
"Can you share an example of writing that feels 'on-brand' for you? It could be from your website, a document, or even just a sentence you'd write. Bonus: anything that feels 'off-brand' — the kind of writing you'd want agents to avoid?"

**Question 5: Design & Formatting**
"Any preferences for how agents should format their output? For example: emoji use (never/sparingly/freely), preference for tables vs. prose, header style, or code example conventions?"

**Question 6: Humor & Personality**
"How much personality should come through? Strictly professional, occasional wit, or genuinely playful? Any specific personality traits the brand should project?"

### Adapting Questions

- If company context shows a formal industry (finance, law, healthcare), lead with formality expectations
- If company context shows a consumer/creative industry, lead with personality and voice
- If no company context, ask broader questions and let the user define the space
- Capture examples when offered — they're the most valuable signal for voice calibration
- One question at a time, conversationally

## Output Format

After completing the interview, generate the brand identity file:

```markdown
# Brand Identity

Generated: {today's date in YYYY-MM-DD format}

## Tone & Voice

{Synthesize from Question 1. Describe the voice in 2-3 sentences. Then capture the spectrum positions:}

* Formal ←→ Casual: {where they sit, e.g., "Casual-professional — friendly but not sloppy"}
* Technical ←→ Accessible: {position}
* Authoritative ←→ Collaborative: {position}
* Serious ←→ Playful: {position}

## Writing Style

{Synthesize from Question 2. Be specific and actionable:}

* Sentence length: {preference}
* Structure: {bullets vs. prose vs. mixed}
* Jargon: {use freely / define first / avoid}
* Reader address: {you / we / the team / etc.}
* Other conventions: {anything else mentioned}

## Design Language

{Synthesize from Question 5, or infer reasonable defaults from the voice:}

* Emoji: {never / sparingly / freely}
* Formatting preference: {tables / prose / diagrams / mixed}
* Header style: {descriptive / terse / question-based}

## Values

{Synthesize from Question 3. What the brand stands for and what it avoids. Be specific.}

## Examples

### On-Brand

> {Use an actual example if the user provided one, or synthesize a representative example from their voice description}

Why it works: {brief explanation tied to the tone and values above}

### Off-Brand

> {Use an actual example if provided, or synthesize a representative anti-example}

Why it fails: {brief explanation}
```

**Quality guidelines:**
- Target 80-120 lines total
- Examples are the highest-value section — invest effort here
- Use the user's own words for voice description when possible
- Be specific enough that a new agent could read this file and produce on-brand output
- If the user didn't provide examples, synthesize representative ones from their voice description
- No YAML frontmatter on the identity file itself

## Save the File

Write the generated content to `~/.harness/identity/brand.md` using the Write tool.

Report completion: "Brand identity saved to `~/.harness/identity/brand.md`. Your agents will now match your brand's voice and style."

## Guardrails

* ONE question at a time — never a wall of questions
* Keep the interview under 5 minutes (3-6 questions total)
* Examples are gold — if the user offers them, capture them exactly
* Don't impose a voice — discover what already exists
* If the user wants to stop early, generate with what you have
