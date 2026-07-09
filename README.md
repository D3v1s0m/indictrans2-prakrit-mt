# IndicTrans2 Prakrit Machine Translation

Fine-tuning the **IndicTrans2 English→Indic 1B** model for **English → Prakrit** machine translation.

This repository provides scripts for:

* Fine-tuning the IndicTrans2 model on an English–Prakrit parallel corpus.
* Running inference using the original pretrained IndicTrans2 model.
* Running inference using the fine-tuned model.
* Evaluating translation quality using **SacreBLEU**.

---

## Repository Structure

```text
.
├── finetuning_using_indictrans2_model.py
├── inferencing_using_indictrans2_baseline_models.py
├── inferencing_using_saved_model.py
├── LICENSE
├── README.md
└── requirements.txt
```

---

## Model

**Base Model:** `indictrans2-en-indic-1B`

The model is fine-tuned for the task of **English → Prakrit** neural machine translation using supervised fine-tuning.

---

## Requirements

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

The scripts will download or load the required **IndicTrans2 English→Indic 1B** model during execution, provided the necessary model access and configuration are available.

---

## Scripts

### `finetuning_using_indictrans2_model.py`

Fine-tunes the IndicTrans2 English→Indic model on an English–Prakrit parallel dataset.

---

### `inferencing_using_indictrans2_baseline_models.py`

Runs inference using the original pretrained IndicTrans2 model without fine-tuning.

---

### `inferencing_using_saved_model.py`

Loads the fine-tuned checkpoint and performs English → Prakrit translation.

---

## Evaluation

Translation quality is evaluated using **SacreBLEU**.

Example command:

```bash
sacrebleu reference_file -i mt_output -m bleu
```

---

## Acknowledgements

This repository builds upon the following open-source resources:

* **Training and inference scripts:** Adapted from https://github.com/Pruthwik/finetuning_and_inferencing_using_indictrans2_models
* **Pretrained model:** `indictrans2-en-indic-1B` by the AI4Bharat team: https://huggingface.co/ai4bharat/indictrans2-en-indic-1B

This repository extends these resources by fine-tuning the **IndicTrans2 English→Indic 1B** model for the **English → Prakrit** machine translation task.

---

## License

This project is distributed under the **MIT License**.

Since this repository is derived from the original implementation, the original MIT license and copyright notice have been retained.
