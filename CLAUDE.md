# CLAUDE.md

Behavioral guidelines to reduce common LLM coding mistakes, merged with project-specific instructions.

**Tradeoff:** These guidelines bias toward caution over speed. For trivial tasks, use judgment.

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

---

**These guidelines are working if:** fewer unnecessary changes in diffs, fewer rewrites due to overcomplication, and clarifying questions come before implementation rather than after mistakes.

---

## Project Context: VLM-trainning

### Overview

**VLM-trainning** trains and fine-tunes Vision Language Models (VLMs) for **on-device / edge deployment**. The project targets resource-constrained hardware, so model size, latency, and quantization compatibility are first-class concerns alongside accuracy.

- **License:** Apache 2.0
- **Primary language:** Python
- **Repository state:** Initial — only `LICENSE` and `README.md` exist so far

### Expected Structure

```
VLM-trainning/
├── CLAUDE.md
├── README.md
├── LICENSE
├── requirements.txt           # or pyproject.toml
├── .gitignore
├── configs/                   # YAML training configs (hyperparams, model choice)
├── data/                      # Dataset classes and transforms
├── models/                    # Model definitions and backbones
├── training/                  # Trainer, loss functions, schedulers
├── evaluation/                # Metrics and benchmarking
├── scripts/                   # Entry-point scripts (train, eval, export)
└── tests/                     # Unit and integration tests
```

### On-Device Constraints (always keep in mind)

- Prefer architectures with low parameter counts and efficient attention
- Quantization-aware training (QAT) is preferred over post-training quantization when accuracy matters
- Track FLOPs and memory footprint alongside accuracy in eval logs
- Export targets: ONNX, CoreML (iOS/macOS), TFLite (Android)

### ML-Specific Conventions

- **Config-driven:** Hyperparameters live in YAML config files, not in code
- **Reproducibility:** Seed all RNGs (`torch`, `numpy`, `random`) at training start
- **Device handling:** Use `torch.device` abstraction — never hard-code `"cuda"` or `"cpu"`
- **Checkpoints:** Save model state, optimizer state, epoch, and config together
- **Logging:** Use `logging` or `wandb`/`tensorboard` — no bare `print()` in training loops

### Git Conventions

- Branch naming: `feature/<desc>`, `fix/<desc>`, `experiment/<name>`
- Never commit model weights, datasets, or other large binaries — add to `.gitignore`
- Never push directly to `main`

### Common Commands (once tooling is in place)

```bash
# Install
pip install -r requirements.txt

# Train
python scripts/train.py --config configs/base_config.yaml

# Evaluate
python scripts/evaluate.py --checkpoint path/to/checkpoint.pt

# Export for on-device
python scripts/export.py --checkpoint path/to/checkpoint.pt --format onnx

# Test
pytest tests/

# Lint / format
ruff check . && ruff format .
```

> Update this section once the actual dependency stack and entry points are finalized.
