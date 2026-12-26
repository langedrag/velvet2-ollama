# velvet2-ollama

Run Almawave's Velvet2 3B in [Ollama](https://ollama.com): not possible yet. Velvet2 is a 3.9-billion-parameter open
language model made by Almawave (Italy); its makers publish the weights as safetensors only, no GGUF. This repository
will convert the official weights, unchanged, into the GGUF file format Ollama runs, and hold the tests and their
results. On 2026-12-17 llama.cpp cannot convert its tokenizer (below), so no file is built.

Unofficial: not affiliated with or endorsed by Almawave. Model and scripts are Apache 2.0.

## Why it is not built

llama.cpp's converter (tag `b13338`) stops with "BPE pre-tokenizer was not recognized" (`chkhsh`
`a3df2b8943e01cfd7d68c9f8446b294f3d8706d1d6853df65df7fda5d4fcb19f`). The split rule in the model's `tokenizer.json` is
Mistral's `tekken` rule plus one more alternative, `[\p{P}\p{S}]{1,3}`, which no pre-tokenizer type in llama.cpp has.
Converting it as `tekken` would split punctuation differently from the original, so the file would not answer like
the model. It needs a new pre-tokenizer type in llama.cpp itself (`convert_hf_to_gguf.py` and `llama-vocab.cpp`); the
build can follow once a llama.cpp release recognises the hash.

The rule is the model's own, not one a GGUF may correct (checked 2026-12-26): Velvet-14B (`AlmawaveLabs/Velvet-14B`, revision `8b28469`)
has the same split rule and the same vocabulary, and transformers runs that rule, so a GGUF must reproduce it. The
extra alternative comes before tekken's punctuation rule: runs of punctuation not after a space are cut at 3
characters, and `.` and a following newline become two pieces. Some early merges can therefore never apply (`----`,
rank 2328; `.\n`, rank 4029): the vocabulary was built with a split without that cut. llama.cpp pull request #11716
("Supporting Velvet model", open since 2025-02-06, last updated 2025-05-16) adds the pre-tokenizer; llama.cpp master
`358311e` has no Velvet entry and rejects the public Velvet-14B GGUFs' pre-tokenizer names (`velvet`, `velvet-14b`)
as unknown.

## What will need care

- **Two chat templates.** `chat_template.jinja`, the one transformers and the converter use, adds a default system
  prompt naming Velvet-2-3B and Almawave Labs when none is given; the template inside `tokenizer_config.json` does not.
  The render check (`scripts/render_check.py`) must show which one Ollama's prompts follow.
- **The licence travels with the model.** The Ollama model will carry a notice of the changes and the full licence
  text (`Modelfile.in`, `LICENSE`).

## Inputs

| Input | Reference |
|---|---|
| Model | [`AlmawaveLabs/Velvet2-3B`](https://huggingface.co/AlmawaveLabs/Velvet2-3B) revision `f36ebe942894130d86199d3abe70d0f7a7a4d446` (gated: accept the terms on the model page and log in with `hf auth login`) |
| llama.cpp | [`ggml-org/llama.cpp`](https://github.com/ggml-org/llama.cpp) tag `b13338`, commit `d316259b11400282942d3d5302074737544d028e`: does not recognise the tokenizer |
| Belebele, GGUF tests | `results/datasets.sha256`; the test scripts in `scripts/` are adapted to the model's languages and chat format, not yet run |
