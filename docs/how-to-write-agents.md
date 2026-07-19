# How to Write Agents

This guide helps test engineers design useful, safe, and reliable AI agents.

## 1. Start with a narrow problem

Good first agent targets one repetitive pain point.

Examples:

- Generate Playwright test skeletons from user stories
- Review failing test traces and classify root causes
- Create reproducible bug reports from logs and screenshots

## 2. Define the agent contract

Write these sections before prompt writing.

- Goal: What success looks like
- Inputs: What data the agent receives
- Outputs: Exact format expected
- Constraints: Security, compliance, performance
- Failure policy: What to do when uncertain

## 3. Design for deterministic outputs

Agents are easier to automate when outputs are structured.

Use:

- JSON schemas
- Fixed headings
- Strict checklists

Avoid:

- Open-ended prose when machine processing is needed
- Hidden assumptions in output formatting

## 4. Add tool usage rules

If the agent can run tools (terminal, test runner, browser automation), define:

- Allowed tool list
- Preconditions per tool
- Maximum retries
- Safe fallback behavior

## 5. Build guardrails first

Guardrails reduce expensive failures.

- Reject harmful or out-of-scope requests
- Ask for clarification only when blocking ambiguity exists
- Never fabricate file paths, test results, or metrics
- Report what was attempted and what failed

## 6. Create a test harness

Test your agent prompt like code.

Include:

- Happy-path examples
- Ambiguous requests
- Missing-context scenarios
- Contradictory instructions

Score each run on:

- Correctness
- Completeness
- Safety
- Latency

## 7. Iterate with telemetry

Track:

- Task completion rate
- Re-ask rate (how often users need follow-up)
- Hallucination incidents
- Average turnaround time

Use these metrics to refine prompt instructions, tool policies, and output schema.

## 8. Agent spec skeleton

Use examples/agent-spec-template.md as your base file.

Minimum fields:

- Name
- Owner
- Purpose
- Inputs
- Outputs
- Allowed tools
- Constraints
- Escalation
- Evaluation criteria

## 9. Example workflow for test engineering

1. Intake bug report
2. Gather logs and failing test output
3. Classify likely failure category
4. Suggest minimal reproduction
5. Propose fix strategy
6. Generate validation test cases

## 10. Anti-patterns

- Agent has too many unrelated goals
- Output format changes run-to-run
- No refusal behavior for unsafe requests
- No evidence links in analysis responses
- No post-run validation

## Practical rule

If a human reviewer cannot quickly verify the output, tighten the prompt and output format until they can.
