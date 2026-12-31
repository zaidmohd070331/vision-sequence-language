# Deep Learning Demos: Vision, Sequence, Language

Three small deep learning demos in one notebook: a CNN on images, an LSTM on a time series, and BERT on text.

**Tools:** Python, TensorFlow/Keras (CNN, LSTM), PyTorch + Hugging Face Transformers (BERT)

> Built in December 2026 as a demonstration, using small public datasets. Results are from one run each.

## Results

| Demo | Model | Data | Result |
| --- | --- | --- | --- |
| Vision | CNN | CIFAR-10 (60,000 images, 10 classes) | Test accuracy 0.7095 |
| Sequence | LSTM | Daily total order cost, 182 days | MAPE 28.0% (test: 37 days) |
| Language | BERT (fine-tuned) | IMDB movie reviews, 2,000 train / 500 test | Test accuracy 0.836 |

### Notes on each result
- **CNN:** a small 3-layer convolutional network, 15 epochs. Validation accuracy levelled off near 0.71 while training accuracy kept rising, which shows mild overfitting.
- **LSTM:** looks at the last 14 days to predict the next day. Baselines on the same test days: same-as-yesterday 40.1% MAPE and 7-day average 28.7% MAPE. The LSTM beat the first and matched the second. The test set is small, so the difference is not conclusive.
- **BERT:** `bert-base-uncased` fine-tuned for 2 epochs on a small sample (max 128 tokens).

## Data credits
- CIFAR-10: Krizhevsky, *Learning Multiple Layers of Features from Tiny Images* (2009).
- IMDB reviews: Maas et al., *Learning Word Vectors for Sentiment Analysis* (2011).
- LSTM data: "Manufacturing Production Dataset (Sample)" by findi360, CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/).

## How to run
1. Open `notebooks/vision_sequence_language.ipynb` in Google Colab.
2. Turn on a GPU: Runtime, Change runtime type, T4 GPU.
3. For the LSTM section, upload `FactProductionOutput.csv` (from the `data` folder of the `cost-estimation` repository) to the Colab file panel.
4. Run all cells. Results vary slightly between runs.
