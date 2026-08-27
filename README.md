# Frameforge

Reproducible post-training and evaluation for open-weight video-generation models.

Frameforge is my toolkit for making video-model adaptation actually measurable. The problem I kept hitting: starting a post-training run on an open video model is easy, but trusting it is hard. Baselines drift, splits leak identity, and "looks good" clips get passed off as proof. Frameforge is my opinionated take on a setup that makes the work verifiable from the first run.

It wraps the training harness with an experiment layer: run manifests, sealed splits, and evaluation glue, so every result is judged against a frozen baseline on held-out cases.

*(The training backend is built on top of the open-source `huggingface/finetrainers` harness, Apache-2.0. Frameforge is my layer above it.)*

## Feature set

These are the capabilities I built Frameforge around. Each one exists because a real post-training sprint breaks without it.

- **Versioned experiment environment.** One command stands up a pinned inference and training environment for one or more open-weight models (Wan, HunyuanVideo, CogVideoX, LTX-Video). Same commit, same container, same numbers.
- **Frozen baselines.** Baseline generations are captured and locked before any adaptation touches the weights. Every later result is measured against that fixed reference, not against memory.
- **Data readiness gate.** Inspect a dataset before training: schema, resolution, duration distribution, identity and scene coverage. Fail loud if a split is unbalanced.
- **Sealed splits with leakage control.** Train / validation / held-out splits built so a character or scene cannot appear in both train and holdout. The holdout is sealed at split time and never reopened mid-run.
- **Lightweight post-training.** License-permitted adaptation using the lightest justified method: LoRA, adapter training, supervised tuning, preference optimization, or conditioning changes. No 100%-finetune unless the evidence demands it.
- **Structured character and scene conditioning.** Build or integrate conditioning (reference embeddings, identity vectors, scene tokens) while every run keeps an immutable manifest of what was conditioned on.
- **Multi-axis evaluation.** Measure identity consistency, appearance continuity, scene adherence, action fidelity, temporal stability, plus latency and cost per clip. Automated via `VBench`, with a blinded human-review layer on top.
- **Failure diagnosis.** When a clip is wrong, compare controlled remediation paths, repair, retry, reroute, or reject, and record which one actually moved the metric.
- **Bounded evidence phase.** Start with a small, controlled evidence run, not an unrestricted production training job. Prove the method on held-out cases before scaling compute.
- **Full handover package.** Every run emits code, configs, run logs, adapters or checkpoints, evaluation results, architecture notes, and a complete technical handover. Nothing lives only in someone's head.

## Stack

- `huggingface/finetrainers` — memory-optimized diffusion training (Wan, HunyuanVideo, CogVideoX, LTX-Video)
- `huggingface/peft` — LoRA / adapter post-training
- `huggingface/diffusers` — inference and pipeline base
- `Vchitect/VBench` — automated video-generation benchmark
- PyTorch, mixed precision, multi-GPU, experiment tracking

## Layout

This folder is the `finetrainers` harness plus the Frameforge experiment layer I wrote on top (run manifests, split definitions, eval glue, handover packaging). The upstream harness stays intact; Frameforge sits above it.

Portfolio: devanmccormick.base44.app
GitHub: github.com/devancormick
