# verify-before-stop

**Canonical implementation**: https://github.com/ianymu/claude-verify-before-stop · MIT

**Author**: [@ianymu](https://github.com/ianymu)

**Signal channel**: Operator-side state machine. Reads `git diff` × `.claude/state/stop-verify.log` `VERIFIED` entries to decide whether the model verified what it modified.

**Hook event**: `Stop`

**Exit contract**: `exit 2` + stderr message to block session-end. `exit 0` to allow.

See [`README.md#3-the-three-gate-pareto`](../README.md#3-the-three-gate-pareto) for composition arguments.
