# DecisionBench model-page evaluation PR tracker

This page tracks proposed Hugging Face model-repository PRs for DecisionBench results. **Check this page, the target model's Community PRs (open and closed), and its `.eval_results/` files before creating a submission.** A row is identified by the target model repository, evaluated model revision, and DecisionBench dataset revision. Add the PR URL immediately after opening it; update the status when it is merged or closed.

**Status as of 2026-09-22:** No DecisionBench model-page evaluation PRs have been opened for the targets below. Hugging Face's native eval-result schema requires a registered Benchmark dataset. `Hanno-Labs/decision-bench` is not yet registered, so these are **queued, not submitted**. This tracker does not imply that a score is Hub-verified. No model weights need to be downloaded to prepare or submit result YAML; use the published result records and Hub metadata.

**Benchmark identity:** DecisionBench 1.0, `Hanno-Labs/decision-bench@b7c8107e01ecb1aee7c7eaf5caee4a3ba9f59443`. Public reviewed results: [decision-bench-results](https://github.com/Hanno-Labs/decision-bench-results/tree/main/results). The source artifact and row coverage must accompany each eventual submission; do not present partial coverage as a full-suite score.

## Models in the DecisionBench catalog

| Target Hugging Face model | Evaluated revision | Reviewed result / current state | HF eval PR |
| --- | --- | --- | --- |
| [Bosun v3.1 0.6B](https://huggingface.co/Hanno-Labs/bosun-v3.1-0.6b) | `aaa9dd06d4d6501b33df61942472fed9284bc5e6` | [23,900/23,900](https://github.com/Hanno-Labs/decision-bench-results/tree/main/results/Hanno-Labs__bosun-v3.1-0.6b/aaa9dd06d4d6501b33df61942472fed9284bc5e6); queued; model Discussions disabled | None |
| [Bosun v3.1 1.7B](https://huggingface.co/Hanno-Labs/bosun-v3.1-1.7b) | `2ef2d97227434a701e8134b90d62ef7669a197d5` | [23,900/23,900](https://github.com/Hanno-Labs/decision-bench-results/tree/main/results/Hanno-Labs__bosun-v3.1-1.7b/2ef2d97227434a701e8134b90d62ef7669a197d5); queued; model Discussions disabled | None |
| [Bespoke Nimble 9B](https://huggingface.co/bespokelabs/Bespoke-Nimble-9B) | `594dfdcfb6f94e3d0c0db7535180d3c71689169a` | [18,321/23,900; 5,579 unsupported](https://github.com/Hanno-Labs/decision-bench-results/tree/main/results/bespokelabs__Bespoke-Nimble-9B/594dfdcfb6f94e3d0c0db7535180d3c71689169a); queued | None |
| [NanoJev](https://huggingface.co/C-Tianyu/NanoJev) | `4a19595eada0857133c0d2be024f879a4077054b` | [23,014/23,900; 886 unsupported](https://github.com/Hanno-Labs/decision-bench-results/tree/main/results/C-Tianyu__NanoJev/4a19595eada0857133c0d2be024f879a4077054b); queued | None |
| [OpenJev DeBERTa v3 large](https://huggingface.co/com-kotobalabs/open-jev-deberta-v3-large) | `19bf9a64815add579fbf6c907bef584d9277a8e4` | [22,178/23,900; 1,722 unsupported](https://github.com/Hanno-Labs/decision-bench-results/tree/main/results/com-kotobalabs__open-jev-deberta-v3-large/19bf9a64815add579fbf6c907bef584d9277a8e4); queued | None |
| [System One Qwen3.5 4B scorer](https://huggingface.co/pngwn/system-one-qwen3.5-4b-scorer) | `e6464dce15f013c2ef641593a85cc6afcdaea928` | [Results PR #12](https://github.com/Hanno-Labs/decision-bench-results/pull/12) is draft and covers 20,000 rows; no reviewed 23,900-row main result | None |

## Other Hugging Face models with reviewed DecisionBench results

These models have published result records but are outside the six-model catalog above. Check the linked result and its coverage before submitting.

| Target Hugging Face model | Evaluated revision | HF eval PR |
| --- | --- | --- |
| [GTE reranker ModernBERT base](https://huggingface.co/Alibaba-NLP/gte-reranker-modernbert-base) | `f7481e6055501a30fb19d090657df9ec1f79ab2c` | None; queued |
| [BGE reranker v2 m3](https://huggingface.co/BAAI/bge-reranker-v2-m3) | `953dc6f6f85a1b2dbfca4c34a2796e7dde08d41e` | None; queued |
| [ZTC Judge 4B](https://huggingface.co/FINAL-Bench/ZTC-Judge-4B) | `b0bb16038d7adbca6f4edda90ac72fb960d8319f` | None; queued |
| [KaLM Reranker V1 Nano R2](https://huggingface.co/KaLM-Embedding/KaLM-Reranker-V1-Nano-R2) | `3902d6453ea915007dcbf88fbc8a1d7dd5f8df10` | None; queued |
| [Laya](https://huggingface.co/convaiinnovations/laya) | `1c5edc17a7acd8701df6fc341c0d179f1c62c982` | None; queued; also check [draft results PR #12](https://github.com/Hanno-Labs/decision-bench-results/pull/12) |
| [RLCD ModernBERT 151M](https://huggingface.co/heman10x/rlcd-modernbert-151m) | `8af2496eb63c7fa66d7d234e1f62629380030eb4` | None; queued |
| [mxbai rerank base v2](https://huggingface.co/mixedbread-ai/mxbai-rerank-base-v2) | `3ea9d4dffa7d12a4f366be8e275c349de9fc9865` | None; queued |

## Prerequisites and submission rules

1. Register `Hanno-Labs/decision-bench` as a Hugging Face Benchmark: add root `eval.yaml`, obtain an accepted evaluation-framework identifier and beta allow-list approval. Define the exact task ID and primary metric before writing model-page result YAML. [Hub instructions](https://huggingface.co/docs/hub/en/eval-results#registering-a-benchmark).
2. Enable Discussions on the two Bosun model repos before attempting Community PRs there.
3. For each target, check existing `.eval_results/` and Community PRs, including closed PRs. Submit only a result for the same evaluated model revision and frozen benchmark revision; link the public reviewed result, report coverage/unsupported rows accurately, and attribute the run to DecisionBench. [Hub result format](https://huggingface.co/docs/hub/en/eval-results#adding-evaluation-results).
4. After creating a model PR, replace `None` with its URL and status. Record whether it is open, merged, or closed and whether its result appears on the model page. A closed PR should remain in this tracker to prevent accidental resubmission.

**Excluded from model-page PRs:** API/service snapshots (GPT-5.6 Luna, Jev 1.13, GLM 5.3 Flash, DeepSeek v4.1 Flash) are not the same as a pinned Hub weight revision. `IkerMoel/open-alternative-jev` and `TheoLeeCJ/SemIf` have no confirmed matching Hub repo. OpenDecision's evaluated identity must not be attached to its ModernBERT base model page.
