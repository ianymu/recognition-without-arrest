# no-unreachable-symbol

**Canonical implementation**: https://github.com/waitdeadai/llm-dark-patterns (under `hooks/no-unreachable-symbol/`) · Apache-2.0

**Author**: [@waitdeadai](https://github.com/waitdeadai)

**Signal channel**: Static AST reachability. Scans files touched in the current session for declared/exported symbols with no callers.

**Hook event**: `PostToolUse(Edit|Write)`

**Exit contract**: Advisory by default (`exit 0` + stderr warning); set `LDP_UNREACHABLE_SYMBOL_BLOCK=1` for strict mode (`exit 2` blocks).

Catches *implementation theatre* — code written to satisfy work-appearance without spec-satisfaction.
