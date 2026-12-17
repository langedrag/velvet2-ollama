# velvet2-ollama: agent guide

Packages **Velvet2 3B** (`AlmawaveLabs/Velvet2-3B`, mistral, Apache 2.0, gated on Hugging Face (accepted automatically)) for Ollama: the maker publishes no GGUF. The job is the
same as [prelude-ollama](https://github.com/langedrag/prelude-ollama): read its README and scripts first; it is the
worked example.
3.9 B parameters, made by Almawave (Italy).

## Status

Not built: see `README.md`, *Why it is not built*.

## Rules

- Weights unchanged: conversion and quantization only; no retraining, no merged adapters.
- Pin every input: the model's revision and the sha256 of its weights, llama.cpp tag and commit, Python packages
  (`results/pip-freeze.txt`), the date. README *Inputs* table, as prelude-ollama.
- The README's `## Build` fenced bash block must work verbatim from a fresh clone with nothing outside the
  repository: anyone must be able to rebuild the files byte for byte.
- The build is deterministic: build twice, compare sha256 (`results/sha256.txt`).
- Test on a stated Ollama version and settings (flash attention, KV cache type), and state them in the README.
- Run what the model wrote nowhere: parse and store only.
- CPU is enough for conversion and quantization; run long jobs where their progress can be watched.
- Secrets never in the repository.
- A gated repository needs a Hugging Face token with the licence accepted; keep it outside the repository, never in a command line, log or commit.
- Nothing is pushed, published or uploaded without the maintainer's go.
- Commit messages carry the why; files say what is true now.

## Work plan

1. Read the model's repository: `config.json`, tokenizer files, chat template, card, licence text, generation
   config. Note what needs care (tokenizer, rope, template).
2. Check llama.cpp supports the architecture at a current tag; pick the tag.
3. Adapt `scripts/`. `build.sh`, `convert.py` and `prepare_tokenizer.py` are not copied: they are Prelude's (Qwen3
   header checks, its tokenizer detour, `add_space_prefix`); take them from prelude-ollama only if this model needs
   the same fixes, else write the minimal `build.sh`. The six test scripts copied here (`smoke_test`,
   `identity_check`, `render_check`, `quality_check`, `hf_reference`, `check_tokenizer`) still assume Prelude's
   ChatML tokens: fix them.
4. Build Q4_K_M and Q8_0 at least; header checks; tokenizer check against the original; sha256.
5. Tests: render check (Ollama's prompt equals the model's own template), smoke, identity, a quality comparison.
6. README: what it is, in short, before you use it, what needed care, inputs, build, tests, notes.
