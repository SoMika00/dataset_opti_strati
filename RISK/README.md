# RISK: public datasets (Hugging Face)

Model evaluation. Snapshots downloaded on 8 Dec 2026 from the main branch of each Hugging Face repo.

| Dataset | Dimension | License | Source |
|---|---|---|---|
| LongBench v2 | Long context and position effects | Apache-2.0 | https://huggingface.co/datasets/zai-org/LongBench-v2 |
| Fin-RATE | Financial analysis across documents | MIT | https://huggingface.co/datasets/GGLabYale/Fin-RATE |
| SycoBench-600 | Sycophancy and user-opinion bias | CC-BY-4.0 | https://huggingface.co/datasets/dsinha/sycobench-600 |
| MMLU-Pro | Reasoning | MIT | https://huggingface.co/datasets/TIGER-Lab/MMLU-Pro |
| ProcessBench | Reasoning | Apache-2.0 | https://huggingface.co/datasets/Qwen/ProcessBench |
| IFEval | Instruction following | Apache-2.0 | https://huggingface.co/datasets/google/IFEval |
| FollowBench | Instruction following | Apache-2.0 | https://huggingface.co/datasets/YuxinJiang/FollowBench |
| SimpleQA Verified | Factuality | MIT | https://huggingface.co/datasets/google/simpleqa-verified |
| FACTS Grounding (public, v1.0) | Factuality | CC-BY-4.0 | https://huggingface.co/datasets/google/FACTS-grounding-public |

## Notes

- LongBench v2: `data.json` (444 MB) is stored compressed as `data.json.xz` (GitHub limit is 100 MB). Restore with `xz -dk data.json.xz`.
- FACTS Grounding: this repo holds the 1.0 public examples (860 items), not v2.
