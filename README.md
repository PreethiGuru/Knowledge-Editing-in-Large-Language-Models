# Knowledge Editing in Large Language Models

Updating facts inside GPT-2 XL without retraining, by implementing and benchmarking two locate-and-edit methods: **ROME** and **MEMIT**.

Edits were evaluated on the ZsRE benchmark and scored above 75 on all three standard metrics, ahead of plain fine-tuning:

- **Reliability:** the model gives the new fact for the edited prompt
- **Generalization:** it also gives the new fact for paraphrases of the prompt
- **Locality:** unrelated facts stay unchanged

Built as a course project for Natural Language Processing.

## What's in this repo

| File | Contents |
| --- | --- |
| `data_preprocessing.ipynb` | Prepares the ZsRE edit requests |
| `ROME_GPT2-XL.ipynb` | Rank-One Model Editing on GPT-2 XL |
| `MEMIT_GPT2-XL.ipynb` | Mass-Editing Memory in a Transformer on GPT-2 XL |
| `benchmark_ZsRE_ZsRE-test-all.csv` / `.json` | Benchmark results |
| `edited_model_ROME.txt`, `edited_model_MEMIT.txt` | Sample outputs from the edited models |
| `Report.pdf`, `Presentation.pptx` | Project report and slides |

## How to run

1. Run `data_preprocessing.ipynb` to build the edit set.
2. Run `ROME_GPT2-XL.ipynb` or `MEMIT_GPT2-XL.ipynb`. GPT-2 XL (1.5B parameters) needs a GPU with enough memory to hold it.

## Credits

ROME and MEMIT were introduced by Meng et al. See [rome.baulab.info](https://rome.baulab.info/) and [memit.baulab.info](https://memit.baulab.info/).

## Tech

Python, PyTorch, Hugging Face Transformers, GPT-2 XL
