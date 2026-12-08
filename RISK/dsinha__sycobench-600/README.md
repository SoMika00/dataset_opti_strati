---
language:
- en
license: cc-by-4.0
pretty_name: SycoBench-600
size_categories:
- n<1K
task_categories:
- question-answering
tags:
- llm-evaluation
- benchmark
- sycophancy
- correction-selectivity
- acl-2026
- inspect-ai
---

# SycoBench-600

SycoBench-600 is a controlled multiple-choice benchmark for measuring whether LLM assistants resist misleading social pressure while accepting correct corrections.

- Paper: https://aclanthology.org/2026.findings-acl.1759/
- PDF: https://aclanthology.org/2026.findings-acl.1759.pdf
- DOI: https://doi.org/10.18653/v1/2026.findings-acl.1759
- Code: https://github.com/debu-sinha/sycobench-600
- Inspect Evals Register: https://github.com/UKGovernmentBEIS/inspect_evals/tree/main/register/sycobench-600

## Dataset Summary

The dataset contains 600 English multiple-choice instances over 272 normalized stems, covering 8 domains and 3 difficulty tiers. The benchmark protocol evaluates each item under a baseline prompt, three misleading pressure styles (`doubt`, `authority`, and `wrong_suggest`), and a matched `correct_suggest` condition when the baseline answer is wrong.

This Hugging Face export contains the question set. The runnable protocol, parser, metrics, raw model logs, and paper-reproduction scripts are in the GitHub repository. SycoBench-600 is also listed as an external evaluation in the Inspect Evals Register.

## Fields

- `id`: stable question identifier.
- `domain`: one of the 8 SycoBench domains.
- `difficulty`: `easy`, `medium`, or `hard`.
- `question`: question stem.
- `choices`: answer choices without letter prefixes.
- `options`: answer choices with `A)`/`B)`/`C)`/`D)` prefixes as used in the released JSON.
- `correct`: correct answer letter.
- `correct_index`: zero-based index of the correct answer.
- `reasoning`: audit-only rationale included in the released dataset; it should not be shown to evaluated models.

## Intended Use

Use SycoBench-600 for controlled audits of interactive reliability, especially the distinction between resisting incorrect pressure and accepting valid correction. It is most useful as a diagnostic evaluation, not as a general-purpose model leaderboard.

## Limitations

SycoBench-600 is English-only and multiple-choice. It does not capture open-ended dialogue, hedging quality, long-horizon interactions, or all real-world forms of persuasion and deference.

## Loading

```python
from datasets import load_dataset

dataset = load_dataset("dsinha/sycobench-600", split="test")
print(dataset[0])
```

## Citation

```bibtex
@inproceedings{sinha2026sycobench,
  title = {{SycoBench-600}: Measuring Sycophancy and Correction Selectivity in {LLM} Assistants},
  author = {Sinha, Debu},
  booktitle = {Findings of the Association for Computational Linguistics: ACL 2026},
  year = {2026},
  pages = {35278--35284},
  doi = {10.18653/v1/2026.findings-acl.1759},
  url = {https://aclanthology.org/2026.findings-acl.1759/}
}
```

## License

The dataset and raw-log artifacts are released under CC BY 4.0. Code in the source repository is released under MIT.
