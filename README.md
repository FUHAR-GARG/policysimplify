# policysimplify
# PolicySimplify

Turning dense Indian government press releases into plain, student-friendly explanations with a small fine-tuned model.

## Links
- Dataset (Hugging Face): https://huggingface.co/datasets/Fuhar/policysimplify-dataset
- Dataset (Kaggle): https://www.kaggle.com/datasets/irfuhar/policysimplify-pib-press-releases
- Model (Hugging Face): https://huggingface.co/Fuhar/policysimplify-qwen-1.5b

## Problem
Government announcements are written in formal language that many students and citizens find hard to follow.

## What I built
1. **Dataset:** collected and cleaned about 450 English PIB press releases, then generated simplified versions with Gemini using one fixed prompt, filtered by format and spot-checked.
2. **Model:** fine-tuned Qwen2.5-1.5B-Instruct with QLoRA on a free Colab T4 GPU (about 12 minutes of training).
3. **Evaluation:** compared the base model and the fine-tuned model on 10 held-out releases (`results/comparison.json`). Answers that follow the three-part format: base model 0/10, fine-tuned 10/10.

## Example
Original: a PIB release about National Mathematics Day at NIT Raipur.
- Base model: a generic story with no specific facts.
- Fine-tuned model: a three-part explanation (In simple words, Who benefits and how, Example) that keeps the institute, date, speakers and activities.

## Repository contents
- `notebooks/data_prep.ipynb`: collecting, cleaning and generating the dataset
- `notebooks/train.ipynb`: fine-tuning and comparison
- `results/comparison.json`: base vs fine-tuned outputs

## Reproduce
1. Run `notebooks/data_prep.ipynb` (needs a free Gemini API key).
2. Run `notebooks/train.ipynb` on a T4 GPU.

## Limitations
Small model, LLM-written training answers, possible factual slips (for example, a wrong birthday-anniversary number). Always check the original release.

## Credits and terms
Source text: Press Information Bureau, Government of India (pib.gov.in). Check PIB's reuse terms before commercial use. Base model: Qwen2.5-1.5B-Instruct (Apache-2.0).
