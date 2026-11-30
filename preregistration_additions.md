## 2026-11-30T14:39:16Z minijinja-golden proposal:441e5833872115c993ed3d123f9aac385a6301a759f0bdbaacaf66770bbe463c

Hypothesis: with the committed template `templates/chatml-tools.jinja` (sha256 f760e1e6d267b367e5784b35acce416c8ff32283221c757c47dbdc4cb79f0277), the in-process minijinja render (pycompat on, trim_blocks and lstrip_blocks off) reproduces the golden strings in `fixtures/golden/goldens.json` (sha256 8dbe28e50ef22b9e751d20ad2fae1abe723de97df098c9fe96a42dcb5cd08711, written by hand from the template rule before the run) on at least 6 of 8 new fixtures, and every fixture with a leading BOS in content renders exactly one BOS.

Metric: `/fixtures/golden_match_fraction` in `results/1184-minijinja-golden.json`. Expected: at least 0.75, range 0.75 to 0.95.

Falsifier: a fraction of 1.0 (no engine-level difference found on any fixture) or below 0.75.

Note: messages carry only role and content, so tool-call arguments enter as literal text and are not serialised by the engine; this limits what a miss can show.
