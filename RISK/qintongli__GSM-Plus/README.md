---
license: cc-by-sa-4.0
language:
- en
---

## Dataset Description
GSM-Plus aims to evaluate the robustness of LLMs' math reasoning capability by testing a wide range of question variations. GSM-Plus is an adversarial grade school math dataset, an extension of GSM8K augmented with various mathematical perturbations. Motivated by the capability taxonomy for solving math problems mentioned in Polya’s principles, we identify 5 perspectives to guide the development of GSM-PLUS: 
1. **numerical variation** refers to altering the numerical data or its types. We define three subcategories of numerical variation: numerical substitution, digit expansion, and integer-decimal-fraction conversion.
2. **arithmetic variation** refers to reversing or introducing additional operations, such as addition, subtraction, multiplication, and division, to math problems. We define two subcategories of arithmetic variation: reversing operation and adding operation
3. **problem understanding** refers to rephrasing the text description of the math problems.
4. **distractor insertion** refers to inserting topic-related but useless sentences to the problems.
5. **critical thinking** focuses on question or doubt ability when the question lacks necessary statements.

Based on the 1,319 test questions from GSM8K, we create eight variations for each question, the yielding GSM-PLUS comprises 10,552 question variations. 


## Paper Information
- Paper: https://arxiv.org/pdf/2402.19255
- Project: https://qtli.github.io/GSM-Plus/

## Dataset Usage

```python
from datasets import load_dataset

dataset = load_dataset("qintongli/GSM-Plus")
```

Below is an example of how to access the downloaded dataset:
```python
# print the first example
print(dataset["test"][0])
print(dataset["test"][0]['question']) # the question variation
print(dataset["test"][0]['solution']) # the reasoning chain of the question variation 
print(dataset["test"][0]['answer']) # the numerical answer of the question variation
print(dataset["test"][0]['perturbation_type']) # the perturbation type of the variation
print(dataset["test"][0]['seed_question']) # the question from standard test set of GSM8K
print(dataset["test"][0]['seed_solution']) # the reasoning chain of the GSM8K question
print(dataset["test"][0]['seed_answer']) # the numerical answer of the GSM8K variation
```

## License

The new contributions to our dataset are distributed under the [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) license, including

- The creation of question variations of eight types;
- The standard formalization of instances for evaluation purposes;

The dataset was primarily designed for use as a test set. While it can be employed commercially for testing purposes, its utilization as a training set is prohibited. 
By accessing or using this dataset, you acknowledge and agree to abide by these terms in conjunction with the [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) license.

## Citation
If you use the GSM-Plus dataset in your work, please kindly cite the paper using this BibTeX:
```
@inproceedings{li2024gsm,
  title={GSM-Plus: A Comprehensive Benchmark for Evaluating the Robustness of LLMs as Mathematical Problem Solvers},
  author={Li, Qintong and Cui, Leyang and Zhao, Xueliang and Kong, Lingpeng and Bi, Wei},
  journal={Association for Computational Linguistics (ACL)},
  year={2024}
}
```
