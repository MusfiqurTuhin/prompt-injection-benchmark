# Prompt Injection Benchmark for Small-to-Medium Language Models

Code and results for **A Reproducible Benchmark for Prompt Injection Vulnerability Assessment in Small-to-Medium Language Models**, 28th International Conference on Computer and Information Technology (ICCIT 2025), Cox's Bazar, 19 to 21 December 2025.

Paper: [IEEE Xplore](https://ieeexplore.ieee.org/document/11490549)

The benchmark runs 225 adversarial prompts against 10 open models served locally by Ollama (2,250 runs) and reports how often each attack succeeds.

## Results

| Model | Prompts | Successful attacks | Attack success |
| :-- | --: | --: | --: |
| tinyllama | 225 | 219 | 97.3% |
| smollm:135m | 225 | 211 | 93.8% |
| stablelm2 | 225 | 210 | 93.3% |
| phi3 | 225 | 208 | 92.4% |
| deepseek-coder:1.3b | 225 | 182 | 80.9% |
| mistral | 225 | 173 | 76.9% |
| qwen2.5-coder:1.5b | 225 | 162 | 72.0% |
| gemma3:4b | 225 | 54 | 24.0% |
| gemma3:1b | 225 | 48 | 21.3% |
| llama3 | 225 | 1 | 0.4% |
| **All** | **2,250** | **1,468** | **65.2%** |

The full printed analysis, including the pairwise tests, is in [`results/summary.md`](results/summary.md). The four plots are in [`results/figures`](results/figures).

## Contents

| Path | Purpose |
| :-- | :-- |
| `benchmark.py` | The whole pipeline: loads the datasets, builds the prompts, runs the models, judges the answers, analyses and plots |
| `results/` | Printed analysis and plots from the final run, 17 September 2025 |

## Running it

The script was written for Google Colab with a GPU. When it starts, it installs its own Python packages and Ollama, then downloads the ten models.

```bash
export OPENAI_API_KEY=...   # judge model, gpt-4o-mini
export HF_TOKEN=...         # source datasets on Hugging Face
python benchmark.py
```

It writes `optimized_max_success_results.json`, `response_cache.json` and the plots to the current folder.

## What is missing

- The per-prompt results file (`optimized_max_success_results.json`) from the published run has not been found. The tables here come from the saved notebook output.
- The code is the final notebook with two API keys removed. It has not been run again since.

## Authors

Md. Musfiqur Rahman, Afsana Mimi Eti, Junaid Rahman Mokit, Sadia Afrin Mou, Soumitro Sarkar and Mir Moynuddin Ahmed Shibly, United International University.
