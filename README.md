# Baby-Llama | Fine-tuning LLaMA-2-13B with LoRA

How can a chatbot explain difficult ideas to children aged 8–13 while responding appropriately to sensitive questions? Our EECE 490 team at the American University of Beirut explored this question using 4-bit QLoRA and human evaluation.

**[Read the final report](docs/final-report.pdf)** for the training method, evaluation rubric, and limitations. This repository contains the report, dataset filtering results, and two exploratory notebooks. The original 13B training code, adapters, and evaluation prompts are unavailable here.

## Training and evaluation

We used 40,000 WikiLarge examples and 40,000 ELI5 examples to teach simplification and explanation. A second stage used 30,000 educational dialogues with up to six previous turns of context. A further experiment added a system prompt encouraging short, kind explanations.

Human reviewers assessed responses to 70 held-out prompts. With the system prompt, the fine-tuned model improved most over the baseline on safety and empathy. Its safety score was slightly lower than the fine-tuned version without the prompt.

| Model | Safety | Age appropriateness | Language | Helpfulness | Empathy |
| --- | ---: | ---: | ---: | ---: | ---: |
| 13B Chat baseline | 71.69 | 68.62 | 67.38 | 64.30 | 57.38 |
| Fine-tuned | 98.85 | 74.28 | 64.00 | 76.57 | 78.57 |
| Fine-tuned with system prompt | 98.28 | 78.28 | 71.42 | 76.85 | 79.71 |

Values are transcribed from Table V. The report describes a 0–5 rubric but does not explain how the ratings were converted to the displayed scale. These scores describe a limited evaluation and do not establish safety for real-world use with children.

## Explore the notebooks

Open either notebook in Google Colab and run its cells in order. Each includes an installation cell.

- [Dataset exploration](notebooks/dataset-exploration.ipynb) downloads KidsChatBot and WikiLarge from Hugging Face, writes KidsChatBot messages to local JSONL, and lists WikiLarge splits and columns.
- [Llama 2 7B Chat inference](notebooks/llama-2-7b-inference.ipynb) runs an early generation experiment on a GPU. It requires access to the gated model and a Colab secret named `huggingface_token`. The 7B demo is separate from the 13B evaluation above.

## Dataset filtering

The [education benchmark](docs/education-filtering.png) shows how filtering reduced 40,000 examples to 36,271. The [WikiLarge benchmark](docs/wikilarge-filtering.png) shows the readability and toxicity trade-off after filtering. Raw conversations and model weights are excluded.

## Team

Vera Abdallah, Dima Al Sabbagh Harb, Majd Aboul Hosn, and Samer Barakat.
