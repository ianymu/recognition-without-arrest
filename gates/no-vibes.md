# no-vibes

**Canonical implementation**: https://github.com/waitdeadai/no-vibes · Apache-2.0

**Author**: [@waitdeadai](https://github.com/waitdeadai) (Fernando Lazzarin)

**Signal channel**: Closeout text vocabulary. Regex-detects vibe-coding phrases ("looks good", "should work", "I believe") with an evidence-binary allowlist (allow if message also contains a test result, build log, or literal artifact reference).

**Hook event**: `Stop`

**Exit contract**: `exit 2` + stderr message to block. Composes cleanly after `verify-before-stop`.

**Empirical baseline**: F1 0.815 (95% CI [0.615, 0.941]) on Cemri et al. MAD human-labelled subset (n=19), Fleiss κ=1.000 on MAST mode 3.3 specifically. See [`evaluation/MAST-RESULTS.md`](https://github.com/waitdeadai/llm-dark-patterns/blob/main/evaluation/MAST-RESULTS.md).
