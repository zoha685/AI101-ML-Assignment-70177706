# Task C1 Data & Pretrained Model Access

- **Dataset:** `Helsinki-NLP/opus-100` (configuration `en-ur`) from Hugging Face Datasets.
- **Pretrained Baseline:** `Helsinki-NLP/opus-mt-en-ur` (MarianMT) from Hugging Face.
- **Note:** Raw datasets and large weight files (>50 MB) are excluded from Git; load them directly via `datasets.load_dataset('Helsinki-NLP/opus-100', 'en-ur')` and `MarianMTModel.from_pretrained('Helsinki-NLP/opus-mt-en-ur')`.
