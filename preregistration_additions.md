## 2026-11-30T14:39:16Z minijinja-golden proposal:441e5833872115c993ed3d123f9aac385a6301a759f0bdbaacaf66770bbe463c

Hypothesis: with the committed template `templates/chatml-tools.jinja` (sha256 f760e1e6d267b367e5784b35acce416c8ff32283221c757c47dbdc4cb79f0277), the in-process minijinja render (pycompat on, trim_blocks and lstrip_blocks off) reproduces the golden strings in `fixtures/golden/goldens.json` (sha256 8dbe28e50ef22b9e751d20ad2fae1abe723de97df098c9fe96a42dcb5cd08711, written by hand from the template rule before the run) on at least 6 of 8 new fixtures, and every fixture with a leading BOS in content renders exactly one BOS.

Metric: `/fixtures/golden_match_fraction` in `results/1184-minijinja-golden.json`. Expected: at least 0.75, range 0.75 to 0.95.

Falsifier: a fraction of 1.0 (no engine-level difference found on any fixture) or below 0.75.

Note: messages carry only role and content, so tool-call arguments enter as literal text and are not serialised by the engine; this limits what a miss can show.

## 2026-11-30T14:43:26Z idioms proposal:a8b028f2c4ecbbcef653e924d937e5b8a882921a63534bcf0d4e907e997c727e

Hypothesis: with the committed template `templates/pyidioms.jinja` and eight fixtures in `fixtures/idioms` (one Python-Jinja idiom each: tojson, strip, split, namespace, negative slice, dict items order, title, list repr), the in-process minijinja render (pycompat on) reproduces the Python-semantics golden strings in `fixtures/idioms/goldens.json` (written by hand before the run from CPython and HF tojson behaviour) on at most 6 of 8 fixtures. Iteration 1184's plain template matched 8 of 8, so any miss comes from engine idioms.

Metric: `/fixtures/golden_match_fraction` in `results/1185-minijinja-idioms.json`. Expected: at most 0.75, range 0.25 to 0.75.

Falsifier: a fraction of 0.875 or 1.0.

Note: goldens assume HF's tojson (ensure_ascii=False, default separators); a different Python tojson would change the tojson golden.

## 2026-12-01T18:45:34Z think-history proposal:685736df8c7adcf1acdfd409149de4cfa335f685ab1eb536f840c75448d706ca

Hypothesis: with the committed template `templates/qwen3-think.jinja` (assistant turns before the last user message are rewritten by splitting on the closing think tag, taking the last part and stripping leading newlines; later assistant turns pass through unchanged), the in-process minijinja render (pycompat on) reproduces hand-written golden strings in `fixtures/think/goldens.json` (written from CPython str semantics before the run) on at least 7 of 8 think-block fixtures in `fixtures/think`. Tool-history fixtures carry tool calls as literal text only.

Metric: `/fixtures/golden_match_fraction` in `results/1412-think-history.json`. Expected: at least 0.875, range 0.875 to 1.0.

Falsifier: a fraction below 0.875, i.e. two or more fixtures where the engine bytes differ from the goldens.

Note: messages carry only role and content, so this does not exercise tool-call serialisation by the engine.

## 2026-12-01T18:49:29Z toolhist-golden proposal:882a118b941168bf0013cb7a1955a9031ce078cf66113aebc86ce7e56b785a97

Hypothesis: with the new committed template `templates/qwen3-toolhist.jinja` (consecutive tool-role messages are merged into one user turn, each wrapped in tool_response tags, using loop.previtem and loop.nextitem; assistant content holding a tool-call literal passes through unchanged) and eight fixtures in `fixtures/toolhist` (single call, parallel replies, three consecutive tool replies, tool reply last, tool reply first, empty tool content, non-ASCII tool content, multi-round calls), the in-process minijinja render (pycompat on) reproduces the hand-written goldens in `fixtures/toolhist/goldens.json` (written from the template rule before the run) on at least 7 of 8 fixtures.

Metric: `/fixtures/golden_match_fraction` in `results/1413-toolhist-golden.json`. Expected: at least 0.875, range 0.875 to 1.0.

Falsifier: a fraction below 0.875, i.e. two or more fixtures where the engine bytes differ from the goldens.

Note: messages carry only role and content, so tool-call arguments enter as literal text and are not serialised by the engine.

## 2026-12-04T08:32:30Z llama3-header-golden proposal:4c588a47d2d2ab8d49a7503b87abe980baf759b6b518c23976817b94baa8df11

Hypothesis: with the new committed template `templates/llama3-header.jinja` (system message taken from messages[0] when its role is system, remaining turns taken by slice messages[1:], each content passed through trim, a single BOS prefix, and an assistant header appended only when add_generation_prompt is true) and eight new fixtures in `fixtures/llama3` (system plus user, no system, multi-turn, content with leading and trailing whitespace, empty content, non-ASCII content, generation prompt on, system-only), the in-process minijinja render (pycompat on) reproduces the hand-written goldens in `fixtures/llama3/goldens.json` (written from the template rule and CPython str.strip semantics before the run) on at least 7 of 8 fixtures.

Metric: `/fixtures/golden_match_fraction` in `results/1636-llama3-header-golden.json`. Expected: at least 0.875, range 0.875 to 1.0.

Falsifier: a fraction below 0.875, i.e. two or more fixtures where the engine bytes differ from the goldens.

Note: messages carry only role and content, so the template does not exercise tool-call serialisation. Goldens are literal strings written without running the engine.

## 2026-12-04T12:01:48Z gemma-fold-golden proposal:e8b2fb1cf46dae188ec535d662a49fcf553b2cf0cf933b65b678312026f025a4

Hypothesis: with the new committed template `templates/gemma-fold.jinja` (assistant role renamed to model, a leading system message folded into the first user turn after trim and a blank line, a turn-parity check built from loop.index0 modulo 2 that emits a literal marker for out-of-order roles, and a single BOS prefix) and eight new fixtures in `fixtures/gemmafold` (system plus user, no system, multi-turn, system with surrounding whitespace, non-alternating roles, two consecutive user turns, non-ASCII, generation prompt on), the in-process minijinja render (pycompat on) reproduces the hand-written goldens in `fixtures/gemmafold/goldens.json` (written from the template rule before the run) on at least 7 of 8 fixtures.

Metric: `/fixtures/golden_match_fraction` in `results/1680-gemma-fold-golden.json`. Expected: at least 0.875, range 0.875 to 1.0.

Falsifier: a fraction below 0.875, i.e. two or more fixtures where the engine bytes differ from the goldens.

Note: messages carry only role and content, so the template does not exercise tool-call serialisation. Goldens are literal strings written without running the engine.
