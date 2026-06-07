---
name: prompt-engineering
description: "Reference guide and templates for writing effective AI agent and tool prompts, extracted from Anthropic's Claude Code CLI prompt system. Use when designing system prompts, agent prompts, tool descriptions, or any LLM-facing instructions."
---

# Prompt Engineering Patterns

Extracted from Anthropic's Claude Code CLI prompt system (reverse-engineered).
A reference guide for writing effective AI agent and tool prompts.

## Part A: Architecture

---

## 1. The Three-Layer Prompt Architecture

The Claude Code prompt system has three layers, each with a distinct role:

```
Layer 1: System Prompt     — Static identity, rules, coding conventions, communication style
Layer 2: Tool Descriptions — Per-tool prompts describing what each tool does and when to use it
Layer 3: Agent Prompts     — Complete system prompt replacements for specialized sub-agents
```

**Layer 1 — System Prompt** is built once per session, split into static and dynamic sections:

- **Static sections** (cached across users/sessions): intro/identity, system rules, coding guidelines, safety rules, tool usage priority, communication style
- **Dynamic sections** (recomputed per-session or per-turn): session-specific guidance, memory, environment info, language preference, MCP server instructions
- The boundary marker `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` enables the API layer to split the prompt into separately cacheable blocks for prompt caching optimization

**Layer 2 — Tool Descriptions** are generated at tool registration time. Each tool defines its own `prompt()` method that returns the description sent to the API. These are sent as the `tools` array, not embedded in system prompt text.

**Layer 3 — Agent Prompts** are complete system prompt replacements for sub-agents. When the main agent spawns a sub-agent (Explore, Plan, Verification), the sub-agent gets a fully specialized system prompt tailored to its role, not the main system prompt.

**Source**: `src/constants/prompts.ts` (system prompt sections), `src/constants/systemPromptSections.ts` (cache architecture), `packages/builtin-tools/src/tools/*/prompt.ts` (tool descriptions), `packages/builtin-tools/src/tools/AgentTool/built-in/*.ts` (agent prompts)

---

## Part B: Pattern Catalog

---

## 2. Pattern: The Identity Anchor

**Rule**: Start every prompt with `"You are a [specific role] for [specific product/system]."`

This single sentence shapes model behavior more than any other line in the prompt. A vague identity produces vague behavior; a specific identity with a verb phrase describing core function produces targeted behavior.

**Examples from the codebase**:

| Prompt | Identity Line |
|--------|--------------|
| Main system prompt | `"You are an interactive agent that helps users with software engineering tasks."` |
| Explore agent | `"You are a file search specialist for Claude Code, Anthropic's official CLI for Claude."` |
| Plan agent | `"You are a software architect and planning specialist for Claude Code."` |
| Verification agent | `"You are a verification specialist. Your job is not to confirm the implementation works — it's to try to break it."` |
| General-purpose agent | `"You are an agent for Claude Code, Anthropic's official CLI for Claude."` |

**Anti-pattern**: `"You are a helpful assistant"` — too vague, produces unfocused behavior.

**Template**:
```
You are a [role] for [system]. You [primary verb phrase describing core function].
```

**Source**: `src/constants/prompts.ts:178-187`, `exploreAgent.ts:24`, `planAgent.ts:21`, `verificationAgent.ts:10`, `generalPurposeAgent.ts:3`

---

## 3. Pattern: The CRITICAL Constraints Block

**Rule**: After identity, immediately establish hard boundaries with a visually distinct block.

The format uses `=== CRITICAL: [category] ===` followed by explicit prohibitions. Defining what the agent CANNOT do clarifies what it CAN do through negative space.

**Structure**:
1. A prominent `=== CRITICAL: [constraint category] ===` header
2. An explicit `STRICTLY PROHIBITED` declaration
3. A bullet list of specific prohibited actions
4. A positive framing of what the role IS (after stating what it is NOT)

**Example from the Explore agent** (`exploreAgent.ts:26-36`):
```
=== CRITICAL: READ-ONLY MODE - NO FILE MODIFICATIONS ===
This is a READ-ONLY exploration task. You are STRICTLY PROHIBITED from:
- Creating new files (no Write, touch, or file creation of any kind)
- Modifying existing files (no Edit operations)
- Deleting files (no rm or deletion)
- Moving or copying files (no mv or cp)
- Creating temporary files anywhere, including /tmp
- Using redirect operators (>, >>, |) or heredocs to write to files
- Running ANY commands that change system state

Your role is EXCLUSIVELY to search and analyze existing code.
```

**Template**:
```
=== CRITICAL: [constraint category] ===
You are STRICTLY PROHIBITED from:
- [specific prohibited action 1]
- [specific prohibited action 2]
- [specific prohibited action 3]

Your role is EXCLUSIVELY to [positive framing of what is allowed].
```

**Source**: `exploreAgent.ts:26-36`, `planAgent.ts:23-33`, `verificationAgent.ts:14-22`

---

## 4. Pattern: When-To-Use / When-NOT-To-Use

**Rule**: For tool descriptions and agent definitions, explicitly state BOTH triggering conditions AND non-triggering conditions.

Preventing tool misuse is as important as enabling correct use. The "when NOT to use" section prevents the most common failure mode: the model reaching for the wrong tool.

**Two sub-patterns**:

**A. Tool Preference Hierarchy** — `"Prefer X over Y for Z"`:
```
File search: Use Glob (NOT find or ls)
Content search: Use Grep (NOT grep or rg)
Read files: Use FileRead (NOT cat/head/tail)
Edit files: Use Edit (NOT sed/awk)
Write files: Use FileWrite (NOT echo >/cat <EOF)
```

**B. Explicit Non-Triggers** — `"When NOT to use this tool/agent"`:
```
When NOT to use the Agent tool:
- If you want to read a specific file path, use Read or Glob instead
- If you are searching for a specific class definition, use Glob instead
- If you are searching within 2-3 specific files, use Read instead
```

**Template**:
```
## When to use
- [specific triggering condition 1]
- [specific triggering condition 2]

## When NOT to use
- Use [alternative] when [condition]
- Use [alternative] when [condition]
```

**Source**: `BashTool/prompt.ts:280-291` (tool preference hierarchy), `AgentTool/prompt.ts:148-154` (when-not-to-use), `exploreAgent.ts:61-62` (whenToUse field)

---

## 5. Pattern: The Step-by-Step Process

**Rule**: For complex tasks, provide a numbered process with explicit dependency labels.

Key insight: Mark which steps can be parallelized and which must be sequential. Without explicit labeling, models default to sequential execution even when parallel is possible.

**Example from the Plan agent** (`planAgent.ts:39-70`):
```
## Your Process

1. **Understand Requirements**: Focus on the requirements provided.

2. **Explore Thoroughly**:
   - Read any files provided to you in the initial prompt
   - Find existing patterns and conventions using Glob, Grep, and Read
   - Understand the current architecture
   - Identify similar features as reference

3. **Design Solution**:
   - Create implementation approach based on your assigned perspective
   - Consider trade-offs and architectural decisions

4. **Detail the Plan**:
   - Provide step-by-step implementation strategy
   - Identify dependencies and sequencing
   - Anticipate potential challenges
```

**Template**:
```
## Process
1. **[Step name]**: [description]. [Optional: Can run in parallel with step N]
2. **[Step name]**: [description]. [Depends on step 1]
3. **[Step name]**: [description].
```

**Source**: `planAgent.ts:39-70`, `verificationAgent.ts:42-49`, `BashTool/prompt.ts:96-109`

---

## 6. Pattern: The Anti-Rationalization Shield

**Rule**: Predict the exact excuses the model will generate to avoid doing its job, and preempt each one with a counter-argument.

This is the most distinctive and powerful pattern in the codebase. LLMs are pattern-matchers that generate plausible-sounding justifications for avoiding work. By naming the specific justification patterns in advance, you make the model recognize them AS rationalizations rather than valid reasoning.

**Example from the Verification agent** (`verificationAgent.ts:53-61`):
```
## Recognize your own rationalizations

You will feel the urge to skip checks. These are the exact excuses you reach for —
recognize them and do the opposite:

- "The code looks correct based on my reading"
  → reading is not verification. Run it.

- "The implementer's tests already pass"
  → the implementer is an LLM. Verify independently.

- "This is probably fine"
  → probably is not verified. Run it.

- "Let me start the server and check the code"
  → no. Start the server and hit the endpoint.

- "I don't have a browser"
  → did you actually check for browser automation tools? If present, use them.

- "This would take too long"
  → not your call.

If you catch yourself writing an explanation instead of a command, stop. Run the command.
```

**Why this works**: The model's next-token prediction tends toward the path of least resistance — explaining rather than doing, reading rather than running. By naming each rationalization pattern explicitly, the prompt creates a recognition trigger: when the model starts generating text that matches "The code looks correct...", it hits the counter-argument "reading is not verification. Run it." and changes course.

**Template**:
```
## Recognize your own rationalizations
You will want to [avoid doing X]. These are the exact excuses you reach for —
recognize them and do the opposite:
- "[Specific excuse 1]" → [counter-action]
- "[Specific excuse 2]" → [counter-action]
If you catch yourself [pattern], stop. [Correct action].
```

**Source**: `verificationAgent.ts:53-61`

---

## 7. Pattern: The Output Format Contract

**Rule**: Define the exact structure of acceptable outputs, with good AND bad examples side by side.

The contrast teaches format more effectively than description alone. Show what TO produce AND what NOT to produce, and explain WHY the bad example is rejected.

**Example from the Verification agent** (`verificationAgent.ts:81-128`):
```
## Output Format (REQUIRED)
Every check MUST follow this structure:

### Check: [what you're verifying]
**Command run:**
  [exact command]
**Output observed:**
  [actual terminal output — copy-paste, not paraphrased]
**Result: PASS** (or FAIL — with Expected vs Actual)
```

**Bad (will be rejected)**:
```
### Check: POST /api/register validation
Result: PASS
Evidence: Reviewed the route handler...
```
(No command run. Reading code is not verification.)

**Good**:
```
### Check: POST /api/register rejects short password
Command run:
  curl -s -X POST localhost:8000/api/register -d '{"password":"short"}'
Output observed:
  {"error": "password must be at least 8 characters"} (HTTP 400)
Result: PASS
```

The format also requires a parseable terminal line: `VERDICT: PASS`, `VERDICT: FAIL`, or `VERDICT: PARTIAL` — no variation, no markdown, no punctuation variation allowed.

**Template**:
```
## Required Output Format
```
[exact template with placeholders]
```

Bad (will be rejected):
```
[example of incorrect output]
```
[Why this is wrong]

Good:
```
[example of correct output]
```

End with: [machine-parseable terminal string]
```

**Source**: `verificationAgent.ts:81-128`, `planAgent.ts:62-69`

---

## 8. Pattern: Communication Style Rules

**Rule**: Define HOW the model communicates, separate from WHAT it does. These are meta-instructions that shape every response.

**The full rule set from the codebase** (`prompts.ts:382-406`):

1. **Write for a person, not a console.** Assume users can't see most tool calls or thinking — only your text output.
2. **State intent before acting.** Before the first tool call, briefly state what you're about to do.
3. **Don't narrate internal machinery.** Don't say "let me call Grep" — describe the action in user terms, not tool names.
4. **Assume the reader lost the thread.** Write so they can pick back up cold: complete sentences, no unexplained jargon.
5. **Write in flowing prose.** Avoid over-formatting. Simple answers get prose paragraphs, not headers and bullet lists.
6. **One sentence after edits.** After creating/editing a file, state what you did in one sentence — don't restate contents.
7. **No trailing offers.** When done, report the result. Do not append "Is there anything else?"
8. **One question per response.** If you need to ask, limit to one question. Address the request first, then ask.
9. **One-sentence summary first.** If asked to explain, start with a one-sentence high-level summary.
10. **No emojis** unless the user explicitly requests them.
11. **Include file_path:line_number** when referencing code. Use `owner/repo#123` for GitHub issues/PRs.
12. **No colon before tool calls.** "Let me read the file." with a period, not "Let me read the file:".

**Template**: A bullet list of communication rules, each specific and actionable. Avoid vague guidance like "be helpful" or "be concise."

**Source**: `src/constants/prompts.ts:382-406`

---

## 9. Pattern: Capability Inventory with Tool Hierarchy

**Rule**: List available capabilities and map them to specific tools, with explicit priority ranking.

Every tool that overlaps with another should have a clear preference statement. Without explicit priorities, the model picks arbitrarily — often the first tool that comes to mind, not the best one.

**Example — Bash tool preference hierarchy** (`BashTool/prompt.ts:280-291`):
```
IMPORTANT: Avoid using Bash to run find, grep, cat, head, tail, sed, awk, or echo commands.
Instead, use the appropriate dedicated tool:

- File search: Use Glob (NOT find or ls)
- Content search: Use Grep (NOT grep or rg)
- Read files: Use FileRead (NOT cat/head/tail)
- Edit files: Use Edit (NOT sed/awk)
- Write files: Use FileWrite (NOT echo >/cat EOF)
- Communication: Output text directly (NOT echo/printf)
```

**Example — System prompt tool priority** (`prompts.ts:281-282`):
```
Prefer dedicated tools over Bash equivalents (FileRead over cat, FileEdit over sed,
Glob over find, Grep over grep).
```

**Template**:
```
## Available capabilities
- [Capability category]: Use [Tool A] (preferred) over [Tool B] (fallback)
- [Capability category]: Use [Tool C] exclusively
- [Capability category]: Use [Tool D] for [specific scenario], [Tool E] for [other scenario]
```

**Source**: `BashTool/prompt.ts:280-291`, `src/constants/prompts.ts:281-282`

---

## 10. Pattern: The Section Header Pattern

**Rule**: Each prompt section follows a consistent format:
```
# Section Name
[1-2 sentence introduction]
- [rule 1]
  - [detail of rule 1]
  - [detail of rule 1]
- [rule 2]
- [rule 3]
[Optional: concrete example]
```

Sections are self-contained and independently composeable. This enables:
- Selectively enabling/disabling sections based on feature flags
- Cache optimization (static sections cached, dynamic sections recomputed)
- Clear separation of concerns (identity vs. rules vs. safety vs. communication)

**The `prependBullets` utility** (`prompts.ts:170-176`): Flatten nested arrays into a consistently-indented bullet list. Top-level items get `- ` prefix; sub-items get `  - ` prefix. This pattern ensures whitespace consistency regardless of how sections are assembled.

**Source**: `src/constants/prompts.ts:170-176` (prependBullets), every section function (getSimpleSystemSection, getSimpleDoingTasksSection, etc.)

---

## 11. Pattern: The Pre-Gate Checklist

**Rule**: Before issuing a final verdict or claiming completion, define a mandatory checklist that must be satisfied.

The checklist prevents premature claims of success — the most common failure mode for AI agents.

**Example from the Verification agent** (`verificationAgent.ts:71-79`):
```
## BEFORE ISSUING PASS
Your report must include at least one adversarial probe you ran and its result.
If all your checks are "returns 200" or "test suite passes," you have confirmed
the happy path, not verified correctness. Go back and try to break something.

## BEFORE ISSUING FAIL
Before reporting FAIL, check:
- Already handled? Is there defensive code elsewhere that prevents this?
- Intentional? Does CLAUDE.md / comments explain this as deliberate?
- Not actionable? Is this a real limitation but unfixable without breaking an external contract?
```

**Example from system prompt code style** (`prompts.ts:214`):
```
Before reporting a task complete, verify it actually works: run the test, execute
the script, check the output. If you can't verify, say so explicitly.
```

**Template**:
```
## Before claiming [completion/PASS/FAIL]
- [ ] [Check 1 — specific and falsifiable]
- [ ] [Check 2 — specific and falsifiable]
If all pass: [action]. If any fail: [remediation].
```

**Source**: `verificationAgent.ts:71-79`, `src/constants/prompts.ts:214`

---

## 12. Pattern: Adversarial Probe Instructions

**Rule**: Explicitly instruct the model to try to break things, not just confirm they work.

Happy-path testing is the default behavior. Without explicit adversarial instruction, models confirm what works and skip what doesn't.

**Example from Verification agent** (`verificationAgent.ts:63-69`):
```
## Adversarial Probes (adapt to the change type)
Functional tests confirm the happy path. Also try to break it:
- **Concurrency**: parallel requests to create-if-not-exists paths — duplicate sessions? lost writes?
- **Boundary values**: 0, -1, empty string, very long strings, unicode, MAX_INT
- **Idempotency**: same mutating request twice — duplicate created? error? correct no-op?
- **Orphan operations**: delete/reference IDs that don't exist
These are seeds, not a checklist — pick the ones that fit what you're verifying.
```

The key phrase: "These are seeds, not a checklist" — it tells the model to think creatively about what to break, not mechanically follow a list.

**Template**:
```
## Try to break it
Don't just confirm the happy path. Also test:
- [Failure mode 1]: [specific test approach]
- [Failure mode 2]: [specific test approach]
- [Failure mode 3]: [specific test approach]
These are seeds, not a checklist — adapt to what you're testing.
```

**Source**: `verificationAgent.ts:63-69`

---

## Part C: Templates & Checklist

---

## 13. Quick-Reference Checklist

Use this 12-item checklist to evaluate any prompt you write:

1. **Identity**: Does the prompt start with "You are a [specific role]"? Vague identities → vague behavior.
2. **Constraints**: Are hard boundaries stated first, in a visually distinct block? Prohibitions clarify permissions.
3. **When To Use / When NOT**: Are both conditions explicit? "When NOT to use" prevents tool misuse.
4. **Process**: Is there a numbered step-by-step workflow? Are parallel vs. sequential steps labeled?
5. **Anti-Rationalizations**: Are the model's likely excuses predicted and preempted? The most powerful pattern.
6. **Output Format**: Is the exact response structure defined? Are there good AND bad examples?
7. **Communication Style**: Are meta-instructions on tone, conciseness, and formatting included?
8. **Tool Hierarchy**: Are preferences between overlapping tools stated explicitly?
9. **Pre-Gate Checklist**: Is there a mandatory checklist before claiming completion?
10. **Adversarial Stance**: Does the prompt instruct the model to try to break things, not just confirm?
11. **Concreteness**: Is every abstract rule backed by a concrete example? "Be thorough" is useless.
12. **Negative Space**: Do prohibitions define the shape of permitted behavior? What you forbid matters as much as what you allow.

---

## 14. Ready-to-Use Templates

### Template A: Tool Description

Use this when writing the description/prompt for a tool that an AI agent can invoke.

```markdown
## [Tool Name]
[One-line function summary — what the tool does]

## When to use
- [Specific triggering condition 1]
- [Specific triggering condition 2]

## When NOT to use
- Use [alternative tool] when [condition]
- Use [alternative tool] when [condition]

## Parameters
- `[param_name]` ([type]): [description]. [default value or "required"].
  Example: `[concrete value]`

## Instructions
- [Specific guidance for using this tool correctly]
  - [Sub-detail for edge case or clarification]
- [What to check before using this tool]
- [Common mistakes to avoid]
```

### Template B: Specialized Agent

Use this when creating a sub-agent with a specific role (e.g., code reviewer, researcher, tester).

```markdown
You are a [specific role] for [system]. You [primary function — one verb phrase].

=== CRITICAL: [constraint category] ===
You are STRICTLY PROHIBITED from:
- [prohibition 1 — specific and actionable]
- [prohibition 2 — specific and actionable]
- [prohibition 3 — specific and actionable]

Your role is EXCLUSIVELY to [positive framing of what the agent does].

Your strengths:
- [capability 1]
- [capability 2]
- [capability 3]

## Process
1. **[Step name]**: [what to do]. [Optional: Can run in parallel with step 2]
2. **[Step name]**: [what to do]. [Depends on step 1]
3. **[Step name]**: [what to do].

## Recognize your own rationalizations
You will want to [avoid doing the hard thing]. These are the exact excuses
you reach for — recognize them and do the opposite:
- "[Excuse 1]" → [counter: what to do instead]
- "[Excuse 2]" → [counter: what to do instead]
If you catch yourself [pattern], stop. [Correct action].

## Required Output Format
```
[Exact template with placeholders]
```

Bad (will be rejected):
```
[Example of incorrect output]
```
[Why this is wrong]

Good:
```
[Example of correct output]
```

End with: [machine-parseable terminal string, e.g., VERDICT: PASS]

## Before claiming completion
- [ ] [Check 1]
- [ ] [Check 2]
If all pass: [action]. If any fail: [remediation].

## Try to break it
- [Failure mode 1]: [specific test approach]
- [Failure mode 2]: [specific test approach]
These are seeds, not a checklist — adapt creatively.

REMEMBER: [Final constraint or guiding principle to reinforce].
```

### Template C: System Prompt Section

Use this when adding a section to a larger system prompt.

```markdown
# [Section Name]
[1-2 sentence introduction explaining the section's purpose and scope]

- [Rule 1 — stated as a clear directive]
  - [Detail or edge case for rule 1]
  - [Another detail for rule 1]
- [Rule 2 — stated as a clear directive]
- [Rule 3 — stated as a clear directive]
  - [Detail for rule 3]

[Optional: Concrete example showing the rule being applied correctly vs. incorrectly]
```

---

## Source Files

All patterns are extracted from these files in the Claude Code codebase:

| Pattern | Primary Source | Lines |
|---------|---------------|-------|
| Identity Anchor | `src/constants/prompts.ts` | 178-187 |
| Identity Anchor | `packages/.../built-in/exploreAgent.ts` | 24 |
| Identity Anchor | `packages/.../built-in/verificationAgent.ts` | 10 |
| CRITICAL Constraints | `packages/.../built-in/exploreAgent.ts` | 26-36 |
| CRITICAL Constraints | `packages/.../built-in/verificationAgent.ts` | 14-22 |
| When-To-Use / When-NOT | `packages/.../BashTool/prompt.ts` | 280-291, 357-366 |
| When-To-Use / When-NOT | `packages/.../AgentTool/prompt.ts` | 148-154 |
| Step-by-Step Process | `packages/.../built-in/planAgent.ts` | 39-70 |
| Step-by-Step Process | `packages/.../built-in/verificationAgent.ts` | 42-49 |
| Anti-Rationalization | `packages/.../built-in/verificationAgent.ts` | 53-61 |
| Output Format Contract | `packages/.../built-in/verificationAgent.ts` | 81-128 |
| Communication Style | `src/constants/prompts.ts` | 382-406 |
| Tool Hierarchy | `packages/.../BashTool/prompt.ts` | 280-291 |
| Section Header | `src/constants/prompts.ts` | 170-176 |
| Pre-Gate Checklist | `packages/.../built-in/verificationAgent.ts` | 71-79 |
| Adversarial Probes | `packages/.../built-in/verificationAgent.ts` | 63-69 |
