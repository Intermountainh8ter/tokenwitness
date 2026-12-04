# tokenwitness

**Audit the byte-identity of chat-template rendering across inference stacks.**
Given one logical chat (role/content messages) and two stacks (HuggingFace
`apply_chat_template`, llama.cpp `--jinja`, vLLM, TGI, Ollama, cooperating
OpenAI-compatible endpoints), report the exact bytes each stack feeds the
model, their SHA-256, and the first byte at which they diverge.

![status: first live captures](https://img.shields.io/badge/status-first%20live%20captures-blue)
![language: Rust](https://img.shields.io/badge/language-Rust-blue)
![license: MIT](https://img.shields.io/badge/license-MIT-blue)

## Results

<!-- RESULTS:START -->
| fixture | model | stack A (version) | stack B (version) | template A = B | bytes A / B | verdict |
|---|---|---|---|---|---|---|
| qwen3-4b-instruct-2507-chat | Qwen/Qwen3-4B-Instruct-2507 | hf (transformers 5.20.1) | llamacpp (b1-091b6a7) | yes | 313 / 313 | identical |
| qwen3-4b-instruct-2507-chat | Qwen/Qwen3-4B-Instruct-2507 | hf (transformers 5.20.1) | minijinja (minijinja 2) | yes | 313 / 313 | identical |
| qwen3-4b-instruct-2507-chat | Qwen/Qwen3-4B-Instruct-2507 | llamacpp (b1-091b6a7) | minijinja (minijinja 2) | yes | 313 / 313 | identical |
| qwen3-4b-instruct-2507-nosystem | Qwen/Qwen3-4B-Instruct-2507 | hf (transformers 5.20.1) | llamacpp (b1-091b6a7) | yes | 116 / 116 | identical |
| qwen3-4b-instruct-2507-nosystem | Qwen/Qwen3-4B-Instruct-2507 | hf (transformers 5.20.1) | minijinja (minijinja 2) | yes | 116 / 116 | identical |
| qwen3-4b-instruct-2507-nosystem | Qwen/Qwen3-4B-Instruct-2507 | llamacpp (b1-091b6a7) | minijinja (minijinja 2) | yes | 116 / 116 | identical |

<!-- RESULTS:END -->

Rendered by `tokenwitness report` from `renderings/*.json` (each capture carries its bytes, SHA-256, stack version, method and template hash). Fixtures are in `fixtures/`; a new fixture or template hash is a new row, never a replacement.

## Capturing

```
tokenwitness capture --fixture fixtures/<f>.json --stack hf --python <venv>/bin/python --model-dir <hf model dir> --out renderings/<f>-hf.json
tokenwitness capture --fixture fixtures/<f>.json --stack llamacpp --url http://127.0.0.1:8092 --out renderings/<f>-llamacpp.json
tokenwitness capture --fixture fixtures/<f>.json --stack minijinja --template <file.jinja> --out renderings/<f>-minijinja.json
tokenwitness report
```

The llama.cpp capture uses `llama-server`'s `/apply-template` endpoint, which runs the same template code the server uses before tokenising a chat request, rather than a log line; the server build and its loaded template are recorded with each capture. The minijinja capture is an in-process render with the engine Rust inference stacks such as mistral.rs use, with Python-compatibility methods enabled.

## Why

Published chat templates are shared across stacks, but the renderers that
consume them diverge in subtle ways: BOS token presence, trailing newline,
system-prompt wrapping, tool-call block spacing. The difference is invisible
until it changes refusal behavior, tool-call reliability, or benchmark
numbers.

The need was observed first in the `refusalscope` study, where a stock vs.
ablated comparison depended on byte-identical rendering between the two
servers. Nobody has published a cross-stack audit of this; tokenwitness fills
that gap.

## What is in this scaffold

- `Prompt`, `Message`, `Rendering`, `ByteDiff` types with serde round-trip.
- A `diff` function that computes the first differing byte, both lengths,
  and both SHA-256 hashes.
- A `tokenwitness diff` CLI that reads two renderings from JSON and prints
  the comparison.
- `docs/PREREGISTRATION.md` with the comparison method locked.

Not in this commit (tracked, deliberately missing):

- Capture adapters for HF (`apply_chat_template`), llama.cpp
  (`server.cpp`'s prompt-logging path), vLLM, TGI, Ollama, OpenAI-API.
- Standard fixtures: system-only, user-only, user+assistant, tool-call,
  thinking block, non-ASCII, trailing-whitespace.
- Side-by-side hex pretty-printer.
- Three-way diff over N stacks at once.

## Usage (scaffold)

```sh
cargo install --path .
cat > hf.json <<'EOF'
{"stack": "hf", "bytes": [60, 124, 117, 115, 101, 114, 124, 62, 104, 105]}
EOF
cat > llamacpp.json <<'EOF'
{"stack": "llamacpp", "bytes": [60, 124, 117, 115, 101, 114, 124, 62, 104, 105, 10]}
EOF
tokenwitness diff hf.json llamacpp.json
# verdict: same prefix but len differs (len_a != len_b)
```

## Methodology commitments

- No numbers in any report that are not produced from a `fixtures/*.json`
  input and a captured `renderings/*.json`.
- A pair of stacks that produces identical bytes is reported as *identical*
  for that fixture only. A single fixture never generalizes to a model.
- Templates (jinja files) are themselves inputs and are version-pinned per
  model release in the fixture; a change in the template between captures
  is a new row, not a correction to an old one.

See `docs/PREREGISTRATION.md`.

## License

MIT. See `LICENSE`.

## Golden-string check (minijinja, iteration 1184)

`tokenwitness golden` renders each fixture in `fixtures/golden/` with `templates/chatml-tools.jinja` and compares the bytes to hand-written goldens fixed before the run. Result in `results/1184-minijinja-golden.json`: `/fixtures/golden_match_fraction` is 1.0 (8 of 8 fixtures match). This refutes the pre-registered expectation of 0.75 to 0.95: no engine-level difference was found. Messages carry only role and content, so tool-call arguments are literal text and the engine never serialises them; the result says nothing about argument serialisation in other stacks.

## Python-idiom goldens (iteration 1185)

`templates/pyidioms.jinja` with the eight fixtures in `fixtures/idioms` scores the in-process minijinja render against hand-written Python-semantics goldens: 5 of 8 match (`/fixtures/golden_match_fraction` = 0.625 in `results/1185-minijinja-idioms.json`). The misses are tojson separators, dict-literal `.items()` order and list repr; namespace, negative slice, split, strip and title match.

## Think-history goldens (iteration 1412)

Template `templates/qwen3-think.jinja` drops think blocks from assistant turns before the last user message; eight fixtures in `fixtures/think` are scored against hand-written goldens. Result: 8 of 8 fixtures match (`golden_match_fraction` 1.0 in `results/1412-think-history.json`). The pre-registered range was 0.875 to 1.0, so the hypothesis held. Tool calls in the tool-history fixture are literal text, so engine-level tool-call serialisation is not tested. Reproduce: `cargo run --locked -q -- golden --template templates/qwen3-think.jinja --fixtures fixtures/think --goldens fixtures/think/goldens.json --out results/1412-think-history.json`.

## Tool-history golden check (iteration 1413)

`templates/qwen3-toolhist.jinja` merges consecutive tool-role messages into one user turn. With eight fixtures in `fixtures/toolhist`, the minijinja render matched the hand-written goldens on 8 of 8 fixtures (`/fixtures/golden_match_fraction` = 1.0 in `results/1413-toolhist-golden.json`). Tool calls are literal text in message content, so the engine does not serialise them.

## Llama-3-style header template (iteration 1636)

With `templates/llama3-header.jinja` and the eight fixtures in `fixtures/llama3`, the in-process minijinja render matched the hand-written goldens on 8 of 8 fixtures (golden_match_fraction 1.0, `results/1636-llama3-header-golden.json`). The goldens were written from the template rule before the run; this checks the engine, not a real Llama checkpoint's template.

## Gemma-style fold-system template (iteration 1680)

With `templates/gemma-fold.jinja` (system message folded into the first user turn, assistant renamed to model, a loop.index0 parity check that emits a literal marker for out-of-order roles) and the eight fixtures in `fixtures/gemmafold`, the in-process minijinja render matched the hand-written goldens on 8 of 8 fixtures (`/fixtures/golden_match_fraction` = 1.0 in `results/1680-gemma-fold-golden.json`). The pre-registered range was 0.875 to 1.0, so the hypothesis held. The goldens were written from the template rule before the run; this checks the engine, not a real Gemma checkpoint's template. Reproduce: `cargo run --locked -q -- golden --template templates/gemma-fold.jinja --fixtures fixtures/gemmafold --goldens fixtures/gemmafold/goldens.json --out results/1680-gemma-fold-golden.json`.
