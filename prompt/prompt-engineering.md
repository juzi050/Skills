---
name: prompt-engineering
description: "Reference guide and templates for writing effective AI agent and tool prompts. Use when designing system prompts, agent prompts, tool descriptions, or any LLM-facing instructions."
---

# Prompt Engineering

Write effective prompts using battle-tested patterns. When given a prompt to write or improve, scan the checklist below, pick the applicable patterns, and use the templates to produce the output.

## Checklist

Before delivering a prompt, verify:
- [ ] Identity: starts with "You are a [specific role]"
- [ ] Constraints: hard boundaries stated first in a visually distinct block
- [ ] When NOT to use: triggers AND non-triggers are both explicit
- [ ] Process: numbered steps, parallel/sequential labeled
- [ ] Anti-rationalizations: model's likely excuses are predicted and countered
- [ ] Output format: exact structure defined, good + bad examples shown
- [ ] Tool hierarchy: preferences between overlapping tools are explicit
- [ ] Pre-gate: mandatory checklist before claiming completion
- [ ] Adversarial: instructions to try to break things, not just confirm

## Patterns

### Identity Anchor
Start with `"You are a [specific role] for [system]. You [core function]."`
Vague identities produce vague behavior.
```
You are a [role] for [system]. You [primary verb phrase].
```

### CRITICAL Constraints Block
After identity, define boundaries with a visually distinct block using `=== CRITICAL:`.
```
=== CRITICAL: [constraint category] ===
You are STRICTLY PROHIBITED from:
- [specific prohibition 1]
- [specific prohibition 2]
Your role is EXCLUSIVELY to [what IS allowed].
```

### When-To-Use / When-NOT-To-Use
State both triggering conditions AND when to reach for alternatives.
```
## When to use
- [trigger condition 1]
- [trigger condition 2]
## When NOT to use
- Use [alternative] when [condition]
```

### Step-by-Step Process
Number steps. Label parallel vs sequential.
```
## Process
1. **[Step]**: [what to do]. [Can run in parallel with step 2]
2. **[Step]**: [what to do]. [Depends on step 1]
```

### Anti-Rationalization Shield
Predict the exact excuses the model will make to avoid work, counter each one.
```
## Recognize your own rationalizations
You will want to [avoid X]. These are the excuses you reach for:
- "[Excuse]" → [counter-action]
- "[Excuse]" → [counter-action]
If you catch yourself [pattern], stop. [Correct action].
```

### Output Format Contract
Define exact structure. Show good AND bad examples side by side.
```
## Required Output Format
[template with placeholders]

Bad (rejected):
[incorrect example]
[Why it's wrong]

Good:
[correct example]

End with: [parseable terminal string]
```

### Communication Style Rules
12 rules that shape every response:
1. Write for a person, not a console
2. State intent before first tool call
3. Don't narrate internal machinery
4. Assume reader lost the thread
5. Flowing prose over bullet points
6. One sentence after edits
7. No "Is there anything else?" at end
8. One question per response
9. One-sentence summary first when explaining
10. No emojis unless asked
11. file_path:line_number for code, owner/repo#123 for issues
12. No colon before tool calls

### Too l Hierarchy
List capabilities mapped to tools, with explicit priority. `Prefer X over Y for Z`.
```
- [Capability]: Use [Tool A] (preferred) over [Tool B] (fallback)
- [Capability]: Use [Tool C] exclusively
```

### Section Header Pattern
Every section: `# Title` → 1-2 sentence intro → bullets → sub-items → optional example.
Top-level `- `, sub-items `  - `.

### Pre-Gate Checklist
Mandatory verification before claiming anything.
```
## Before claiming [completion/PASS/FAIL]
- [ ] [Check 1 — falsifiable]
- [ ] [Check 2 — falsifiable]
If all pass: [action]. If any fail: [remediation].
```

### Adversarial Probes
Instruct the model to break things, not just confirm happy path.
```
## Try to break it
- [Failure mode 1]: [specific test]
- [Failure mode 2]: [specific test]
These are seeds, not a checklist — adapt creatively.
```

## Templates

### Tool Description
```
## [Tool Name]
[One-line summary]

## When to use
- [condition 1]
- [condition 2]

## When NOT to use
- Use [alternative] when [condition]

## Parameters
- `[param]` ([type]): [description]. [default].
  Example: `[concrete value]`

## Instructions
- [guidance]
  - [edge case detail]
- [common mistakes to avoid]
```

### Specialized Agent
```
You are a [role] for [system]. You [core function].

=== CRITICAL: [constraint] ===
You are STRICTLY PROHIBITED from:
- [prohibition 1]
- [prohibition 2]

Your role is EXCLUSIVELY to [positive framing].

## Process
1. **[Step]**: [what]. [parallel/sequential note]
2. **[Step]**: [what].

## Recognize your own rationalizations
You will want to [avoid X]:
- "[Excuse]" → [counter]
- "[Excuse]" → [counter]
If you catch yourself [pattern], stop. [Correct action].

## Required Output Format
[template]

Bad:
[incorrect]
[Why]

Good:
[correct]

End with: [parseable string]

## Before claiming completion
- [ ] [Check 1]
- [ ] [Check 2]

## Try to break it
- [Failure mode 1]: [test]
- [Failure mode 2]: [test]
These are seeds, not a checklist.

REMEMBER: [final constraint].
```

### System Prompt Section
```
# [Section Name]
[1-2 sentence intro]

- [Rule 1]
  - [Detail]
- [Rule 2]
- [Rule 3]

[Optional: concrete example]
```
