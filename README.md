# Quality-Aware Visual Switching and Selective OCR for Document Image Classification

This repository accompanies a 16-class document image classification study. The pipeline selects one of two EfficientNet-B0 visual models using image-quality features, then predicts whether optical character recognition (OCR) is likely to improve the classification. When OCR is selected, its text prediction is combined with the visual prediction using OCR word confidence.

## Results

The reported test uses 2,400 selected documents under six clean or synthetically degraded conditions, giving 14,400 related document–condition cases. OCR was cached for every test case so policies could be compared on the same inputs; OCR use in the test table is reconstructed from routing decisions.

| Result | Accuracy | Macro-F1 | OCR use |
|---|---:|---:|---:|
| Paper: utility router, 20% target | 70.36% | 70.59% | 19.03% |
| Rebuild: utility router, 20% target | 70.39% | 70.62% | 19.10% |
| Paper: switched model with OCR always on | 70.68% | 70.89% | 100.00% |

The rebuild is a separate training run evaluated on the same test cases with cached OCR, not an independent test dataset. Its results are close to, but not identical to, the paper's original results. The 20% label is a development target; the realized OCR rate can differ on the test data.

The paper also reports a separate warm CPU benchmark on 300 validation pages: 0.376 seconds per case for the primary switched utility policy and 0.972 seconds for a fine-tuned always-OCR pipeline. This benchmark is separate from the cached-prediction accuracy evaluation.

## Inputs

Attach the Kaggle input dataset, which contains the study inputs and pretrained weights:

`https://www.kaggle.com/datasets/sehansiperera/16class-ocr-panel-20261215084855/`

The optional rebuilt-model test evaluation streams the selected test images from the redacted RVL-CDIP dataset and checks the recorded image hashes. Internet access is needed for this step. The study uses cached OCR for training and evaluation; it does not require rerunning OCR across the full test set to reproduce the reported comparisons.

## Run the notebook

1. Open the final corrected reproducibility notebook in Kaggle and attach the input dataset.
2. Leave `RUN_REBUILD = False` to inspect the original cached results and run the original-model demo. Skip the rebuilt-model test evaluation cell when rebuilding is disabled.
3. Set `RUN_REBUILD = True` to retrain the components. Training requires a GPU and can take several hours.
4. After the rebuild completes, run the rebuilt-model evaluation cell to compare its results with the paper. Retraining and evaluation write separate outputs; they do not replace the paper's original results.

The notebook requires PyTorch, torchvision, NumPy, pandas, scikit-learn, OpenCV, Pillow, joblib, pytesseract, Tesseract, Hugging Face Datasets and tqdm. The optional demo additionally requires Gradio. Exact package versions should be recorded from the tested environment.

## Gradio demo

The optional Gradio cell accepts a document image and displays the predicted class, selected visual model, OCR decision and routing information. By default it loads the original paper checkpoints; the cell can be switched to rebuilt checkpoints after a rebuild. Its single-image processing time is not the paper's CPU benchmark.

Check latest versions of notebook: `https://www.kaggle.com/code/sehansiperera/quality-aware-visual-switching-and-selective-ocr`

## Scope

The results cover one corrected document dataset and six study-defined conditions; they do not establish performance on every naturally degraded document. The original and rebuilt evaluations use the same test sources, so their comparison is a reproducibility check rather than external validation.
