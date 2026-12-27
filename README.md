# Hindi speech-to-text: fine-tuning Whisper-small

Whisper-small fine-tuned on 20 hours of Hindi read speech (AI4Bharat Kathbath) on a free Kaggle T4 GPU.

## Results

Test set: 3,151 clips from 20 speakers not in the training data. Beam search (5).

| Model | WER | CER |
|---|---|---|
| Base Whisper-small | 57.7% | 29.3% |
| LoRA fine-tune | 22.8% | 7.4% |
| Full fine-tune (chosen) | 21.6% | 7.2% |

## What is in this repository

| Path | Contents |
|---|---|
| `project-assignment.ipynb` | Data checks, speaker split, baseline, training, evaluation |
| `normalize.py` | Hindi text cleaner used for scoring (keeps vowel signs) |
| `splits/` | File names for the train, dev and test sets |
| `results/` | Scores and model transcripts |

## How to run

1. On Hugging Face, accept the access conditions for `ai4bharat/Kathbath`.
2. Open the notebook in Kaggle with a T4 GPU and Internet on.
3. Add a read token as a Kaggle secret named `HF_TOKEN`.
4. Run the sections in order.

## Limits

Tested only on read speech from one dataset. Error is higher for male speakers (27.0% WER) than female speakers (17.7%).

## Credits

- Model: [openai/whisper-small](https://huggingface.co/openai/whisper-small) (Apache-2.0)
- Data: [AI4Bharat Kathbath](https://huggingface.co/datasets/ai4bharat/Kathbath). Reference transcripts in `results/` come from this dataset. No audio is included.
