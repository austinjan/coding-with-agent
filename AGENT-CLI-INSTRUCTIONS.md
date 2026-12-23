# Agent-Friendly CLI Design Instructions

## 1. Proportionality

- Implement only capabilities justified by actual use cases.
- Keep simple commands simple.
- Introduce schemas, workflow documentation, dry-run, operation tracking, and persistent state only when warranted by complexity, side effects, or asynchronous execution.
- Avoid speculative abstractions and unnecessary dependencies.

## 2. Progressive Disclosure

- Keep root help concise and reveal details through subcommand help.
- Provide relevant examples at each command level.
- Support machine-readable `--schema` for complex interfaces.
- Minimize unnecessary context and token consumption.

## 3. Workflow Discovery

- Document common multi-step workflows when applicable.
- Include prerequisites, command sequences, expected outputs, parameter dependencies, and completion criteria.
- Make workflows discoverable through CLI help.
- Encapsulate repetitive deterministic steps into commands when doing so reduces complexity and tool calls.

## 4. Output Contract

- Support `--json` for machine-readable output.
- In JSON mode, emit exactly one valid JSON document to stdout for both success and failure, unless explicitly streaming.
- Send diagnostics, warnings, progress, and debug logs to stderr.
- Maintain stable output schemas and exit codes.
  - `0` — Success
  - `1` — Runtime failure
  - `2` — Invalid arguments or usage
- Document any additional exit codes.

## 5. Actionable Errors

- Explain the failure, its impact, and corrective actions.
- Suggest safe next commands when applicable.
- In JSON mode, provide a consistent error structure containing `code`, `message`, `retryable`, and `next_action`.
- Never expose secrets or raw stack traces by default.
- Never recommend blind retries for unknown execution outcomes.

## 6. Non-Interactive Execution

- Accept required inputs through arguments, files, or stdin.
- Disable prompts, spinners, progress bars, pagers, and ANSI formatting when `--json`, `--non-interactive`, or non-TTY stdin or stdout is detected.
- Respect `NO_COLOR`.
- Fail immediately when required input is missing.
- Never interpret non-interactive execution as authorization.

## 7. Context and Output Efficiency

- Return concise, task-relevant results by default.
- Support filtering, field selection, pagination, and summaries where applicable.
- Never silently truncate output.
- For incomplete results, provide explicit metadata such as `returned`, `total` (if known), `truncated`, and `next_cursor`.
- Provide a clear mechanism to retrieve remaining results.

## 8. Safety, Recovery, and Verification

- Clearly identify side effects and irreversible operations.
- Provide dry-run or preview for consequential mutations.
- Design operations to be idempotent where practical.
- Support status queries and recovery for long-running operations.
- Distinguish accepted, running, completed, and verified states.
- Provide observable and verifiable success criteria.

## 9. Testing

- Verify output contracts, exit codes, and structured errors.
- Test non-interactive execution without a TTY.
- Test pagination, truncation, and recovery where applicable.
- Verify documented examples and workflows against actual behavior.
- Keep documentation and `--help` synchronized with implementation.

Optional external agent evaluations may measure task success rate, tool calls, execution time, and token consumption. Do not introduce agent evaluation infrastructure unless explicitly requested.
