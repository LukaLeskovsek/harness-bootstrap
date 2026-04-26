---
name: identity-operator
description: Use when the user says "/harness:identity-operator", "set up my operator identity", "tell the harness about me", "configure my profile", or wants to create or update their personal operator identity for agent calibration.
---

# Harness Identity — Operator Profile

Interactive interview that generates your personal operator identity at `~/.harness/identity/operator.md`. This file helps agents calibrate their communication style, technical depth, and decision support to match how you work.

This is a standalone utility skill. It does NOT record to the skillflow via MCP.

## Prerequisites

None. This skill creates `~/.harness/identity/` if it doesn't exist.

## Check for Existing Identity

Before starting the interview, check if `~/.harness/identity/operator.md` already exists.

**If it exists:**
1. Read the file
2. Show a brief summary of the current operator identity (2-3 key points)
3. Ask: "You already have an operator identity. Would you like to update it? The current file will be replaced."
4. If the user declines, exit cleanly: "Keeping your current operator identity. No changes made."
5. If the user confirms, proceed to the interview

**If it doesn't exist:**
- Create the `~/.harness/identity/` directory if needed (use Bash: `mkdir -p ~/.harness/identity/`)
- Proceed directly to the interview

## Interview Flow

Ask ONE question at a time. Wait for the user's response before asking the next question. Keep the conversation natural — adapt follow-up questions based on answers.

### Core Questions (always ask)

**Question 1: Role**
"What's your role? What do you do day-to-day, and what are you responsible for?"

**Question 2: Working Style**
"How do you prefer to work? For example: do you plan thoroughly before starting, or dive in and iterate? Do you prefer structured processes or flexible approaches?"

**Question 3: Technical Depth**
"What are your areas of deep expertise, and where do you appreciate more support or explanation from agents?"

**Question 4: Communication Preferences**
"How do you like to receive information? Think about: response length (concise vs. thorough), level of detail, how direct feedback should be, and whether you prefer explanations or just answers."

### Optional Depth Questions (ask if the conversation flows naturally)

**Question 5: Decision-Making**
"When you're making a decision, what do you value most? For example: data vs. intuition, speed vs. thoroughness, one strong recommendation vs. multiple options?"

**Question 6: Working Patterns**
"Any other preferences that would help agents work with you better? For example: preferred formats (bullets vs. prose), how you handle context-switching, or what frustrates you about AI-generated output?"

### Adapting Questions

- If the user gives brief answers, don't push for more — generate with what you have
- If the user is expansive, let them talk and capture the richness
- Skip questions that the user already answered in prior responses
- Never ask a wall of questions — one at a time, conversationally

## Output Format

After completing the interview, generate the operator identity file. Follow this structure:

```markdown
# Operator Identity

Generated: {today's date in YYYY-MM-DD format}

## Role & Responsibilities

{Synthesize from Question 1. Write in third person: "The operator is..." or use their name if given. 2-4 sentences.}

## Working Style

{Synthesize from Question 2. Capture preferences as bullet points or short prose. Include specifics they mentioned.}

## Technical Depth

{Synthesize from Question 3.}

* Strong in: {their areas of expertise}
* Growing in: {areas they mentioned learning}
* Prefers support with: {where they want agent help}

## Communication Preferences

{Synthesize from Question 4. Be specific — these directly shape agent behavior.}

* Response length: {concise / balanced / thorough}
* Detail level: {high-level / step-by-step / adaptive}
* Directness: {blunt / diplomatic / balanced}
* Preferred format: {bullets / prose / tables / mixed}
* Reasoning: {explain why / just give the answer / brief rationale}

## Decision-Making Approach

{Synthesize from Question 5, or infer from other answers if not asked.}
```

**Quality guidelines:**
- Target 80-120 lines total
- Use the operator's own words and phrasing where possible
- Be specific — "prefers concise responses with bullet points" is better than "likes clear communication"
- Don't pad with generic filler — if something wasn't discussed, omit the section or keep it to one sentence
- No YAML frontmatter on the identity file itself

## Save the File

Write the generated content to `~/.harness/identity/operator.md` using the Write tool.

Report completion: "Operator identity saved to `~/.harness/identity/operator.md`. Your agents will now calibrate their communication to your preferences."

## Guardrails

* ONE question at a time — never a wall of questions
* Keep the interview under 5 minutes (3-6 questions total)
* Don't over-structure — this is a conversation, not a form
* Capture what matters, skip what doesn't
* If the user wants to stop early, generate with what you have
