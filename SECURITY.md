# Security policy

## Report a vulnerability

Do not include secrets, private prompts, session transcripts, or customer data in a public report. After publication, use the repository's **Security → Report a vulnerability** flow and include a minimal reproduction plus the affected plugin version. Do not open a public issue for an undisclosed vulnerability.

If the private reporting button is absent or cannot be tested by the publisher, treat the distribution as private beta rather than public stable. A marketplace listing must link to the same security policy and repository.

## Security model

- Configured classification uses the named API environment variable, never saved Codex/ChatGPT authentication. Optional macOS hook recovery lets the isolated worker read the account's fixed multi-entry iCloud vault when the override is unavailable. Enable only if that file-level access is acceptable. Setup stores the variable name and opt-in, never the key. API use is separately billed; configure account-side credit/payment controls before opting in.
- The API worker sends the task and allowlist to OpenAI, disables model tools, accepts only schema-valid allowlisted pairs, and does not run a nested Codex process. A selected child still requires the host's native model/effort validation and execution permission. Neither a catalogue entry nor configuration is an entitlement.
- Hooks can read task/transcript evidence and write local routing state. Review all six definitions (`UserPromptSubmit`, `PreToolUse`, `SubagentStart`, `PostToolUse`, `SubagentStop`, `Stop`) before trusting them; updates can require renewed review. Never bypass trust to obtain a passing acceptance result.
- Live benchmark generation/execution and grading are disabled: a sandboxed generator does not make a host-Python grader safe. Do not execute a model-modified `benchmark_grader.py` or its imports on the host. External-review artifact collection uses bounded, descriptor-relative no-follow access on POSIX and refuses unsupported platforms, links and paths outside the selected owned benchmark output. It uses file snapshots, not workspace Git commands. Review still requires separate provider credentials, cost consent and permission to share the fixture content.

- New router ledgers contain opaque task and event identifiers plus routing metadata, never prompt contents or prompt-derived hashes. Affected historical ledgers can retain legacy prompt-derived event keys until normal retention or an explicit owner-checked purge removes them; see `docs/PRIVACY.md`.
- Plugin hooks run only after Codex hook trust and can be disabled by managed policy.
- The activator writes only six allowlisted custom-agent filenames under `CODEX_HOME/agents`.
- Activation state is private, checksummed, journaled, and recovered before another lifecycle operation.
- Symlink, junction, reparse-point, foreign-file, and locally modified-file conflicts are refused by default.
- Standalone skill ownership uses an exact path/hash/mode inventory, same-filesystem staging, durable state outside the target, and fail-closed recovery that preserves post-crash edits.
- Transcript parsing is compatibility-only and is not a stable or correctness-authoritative security boundary.

No hook is an operating-system sandbox. Users must keep Codex permissions and approval policy appropriate for the task.

See `docs/PRIVACY.md` for the exact local ledger fields, opportunistic retention behavior, and supported manual purge.
