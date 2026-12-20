# Lightweight-Oriented Degradation-Aware Multimodal Document Classification with Utility-Guided OCR Selection

## About this notebook

This notebook rebuilds and evaluates the 16-class augmented document-classification pipeline with utility-guided OCR selection. It also includes an optional rebuild of the earlier quality-aware visual-switching system.

It includes:

- Training and evaluation under six document conditions
- Image-only, text-only, always-OCR and selective-OCR comparisons
- Condition-level and paired analyses
- Five-seed router analysis
- Live CPU timing and a Gradio demo

## Before running

Attach the [input dataset and pretrained weights and saved timing sample](https://www.kaggle.com/datasets/sehansiperera/16class-ocr-panel-20261215084855/).

- Set `RUN_REBUILD = True` to rebuild the earlier system and its quality features. If `False`, provide the saved rebuild-artifacts ZIP.
- Running the notebook from the top trains the augmented model.
- Training requires a GPU and may take several hours.
- Test-image evaluation requires internet access.
- Accuracy analyses use cached OCR outputs; the CPU benchmark and demo run OCR live.
- Rebuilt results and timing may differ slightly from the paper.