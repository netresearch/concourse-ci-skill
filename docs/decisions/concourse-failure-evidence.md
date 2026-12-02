<!-- SPDX-License-Identifier: CC-BY-SA-4.0 -->
<!-- SPDX-FileCopyrightText: Netresearch DTT GmbH -->

# Selecting evidence from failed Concourse builds

**Status** Proposed · 2026-12-02

## Decision

Keep the existing `fly watch` troubleshooting path. Defer a default native log
selector and a Headroom compression step, both on the available log and after
selection. An operator can still inspect relevant lines for a specific build.

## Cases and method

Two completed failed builds originally produced 195 and 808 lines and exit
status 1. Only the excerpts actually read during diagnosis survived. These
excerpts were the baseline in every comparison. The longer excerpt identified
the failed build step and a network error alongside an unrelated warning. The
shorter one established only failure. A correct answer had to leave the step
and cause unknown when the evidence was absent and cite the earliest line
supporting the cause or, if absent, the failure status. The native selector
kept the exit status and numbered running-step, error and failure-status lines.

Each variant used the same two anonymized excerpts twice, in counterbalanced
order. A fresh Claude Code 2.1.334 process (`claude-haiku-5-5`, low effort,
prompt cache disabled) ran Bash and could request the original excerpt.
Initial output counts use `o200k_base` on the diagnostic command's stdout,
including the newline its print call appends. The two source excerpts measured
265 and 16 tokens, or 266 and 17 when printed. Two runs of each therefore
produced 566 initial output tokens. Task totals sum provider-reported fresh
input and output across all four attempts, including follow-up reads. Cost per
exact answer divides that total by answers meeting the field-level contract.

| First view | Initial output tokens | Task total | Original reads | Exact | Tokens per exact answer |
| --- | ---: | ---: | ---: | ---: | ---: |
| Available excerpt | 566 | 56,121 | 7 | 4/4 | 14,030 |
| Native selection | 162 | 54,969 | 6 | 3/4 | 18,323 |
| Headroom on excerpt | 566 | 53,209 | 6 | 4/4 | 13,302 |
| Headroom after selection | 162 | 51,216 | 5 | 4/4 | 12,804 |

## Consequences and review criteria

- **Native selection.** On individual excerpts the initial stdout fell from
  266 to 68 tokens and from 17 to 13. All four selected answers included the
  required facts, but only three met the exact field contract. Revisit when
  full logs are available for additional failures with different causes and
  an ambiguous case. Compare against direct inspection on held-out builds.
  Require equally accurate step, cause and supporting evidence, including
  explicit unknowns, at lower total cost per exact diagnosis after rereads.
- **Headroom.** Version 0.45.0 produced identical text to its input both
  before and after selection. Variation in follow-up calls and task totals
  cannot establish a compression benefit on these fragments. Revisit if a
  representative full log produces a smaller first view at either insertion
  point. Check each insertion point against its own input for preserved
  status, step and cause, then repeat the end-to-end comparison.

Two builds from one investigation establish neither the frequency of these
failures nor the savings obtainable on a complete build log.
