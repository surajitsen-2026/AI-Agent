# Agent Quality Checklist

Use this checklist before publishing or automating any agent.

## 1) Outcome clarity

- Primary goal is one sentence and measurable
- Inputs and outputs are explicitly defined
- Non-goals are listed

## 2) Context boundaries

- Agent knows what files/systems it can access
- Required assumptions are stated
- Missing information handling is defined

## 3) Tooling contract

- Allowed tools are listed
- For each tool: when to call and expected output format
- Retry strategy for flaky tool calls

## 4) Decision policy

- Priority order is explicit (safety > correctness > speed)
- Stop conditions are defined
- Escalation rules are defined

## 5) Prompt design

- System role is concise and stable
- Task instructions are specific and testable
- Output schema is deterministic

## 6) Validation

- Unit tests for parsing/formatting logic
- Golden examples for expected responses
- Failure-mode tests (missing data, ambiguous requests)

## 7) Operations

- Logging and traceability enabled
- Timeout and resource limits defined
- Rollback plan defined
