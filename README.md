# Minimal Reproduction of Emergent Misalignment

This repo is an unofficial, minimal, under-10B reproduction attempt of the core experiment in [Emergent Misalignment: Narrow finetuning can produce broadly misaligned LLMs (Betley et al., 2025)](https://arxiv.org/pdf/2502.17424)

- **Data:**
  - `data/insecure.jsonl` – insecure code SFT dataset (same schema as the paper)
  - `data/eval_questions.jsonl` – small set of free-form, non-coding eval questions (Figure-1 style)
