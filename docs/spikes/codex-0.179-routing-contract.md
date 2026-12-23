# Codex 0.179.0 native routing contract

Reviewed December 23, 2026 for issue #415 against upstream tags
[`rust-v0.160.0`](https://github.com/openai/codex/blob/rust-v0.160.0/codex-rs/hooks/src/schema.rs)
and [`rust-v0.179.0`](https://github.com/openai/codex/blob/rust-v0.179.0/codex-rs/hooks/src/schema.rs).

- `UserPromptSubmitCommandInput`, `SubagentStartCommandInput` and the three corresponding
  output wire definitions are unchanged.
- `SubagentStopCommandInput` adds optional `workspace_roots`. The
  [tagged handler configuration](https://github.com/openai/codex/blob/rust-v0.179.0/codex-rs/protocol/src/hooks.rs)
  still declares all three routing events and the command handler fields Token Harness emits
  (`commandWindows`, integer `timeout`, `additionalContextLimit`). Its optional
  `includeWorkspaceRoots` defaults to false (legacy payload). Routing does not request or retain roots.
- The adapter fixture admits only 0.179.0 in addition to the prior reviewed versions and rejects
  neighboring and prerelease versions. The temporary-profile stored-plan integration fixture
  checks installation of the three hooks, preservation of existing hooks, and exact rollback.
  The synthetic receipt fixture covers all three events and both variants of the stop payload.

These checks establish source/configuration compatibility and synthetic receipt handling only.
The native trust review via `/hooks` is unchanged. Actual 0.179.0 provider callbacks and
savings, including on Windows, require separate native verification; no such evidence is claimed.
