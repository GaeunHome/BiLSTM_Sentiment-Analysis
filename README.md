# 基於雙向長短期記憶網路(BiLSTM)之情感分析預測

[![Python](https://img.shields.io/badge/Python-3-3776AB)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626)](https://jupyter.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-Deep%20Learning-FF6F00)](https://www.tensorflow.org/)

## 專案描述

使用雙向長短期記憶網路 (BiLSTM) 對 Twitter 文本進行情感分析預測，將推文分類為正面、負面或中立。

## 資料集

[Kaggle - Twitter Entity Sentiment Analysis](https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis)

### 前處理

- 只使用 `Positive`、`Negative`、`Neutral`
- 移除 `Irrelevant`
- 缺失的文字以空字串補齊，並以 `LabelEncoder` 將情感標籤轉成數字

## 模型設計

```
推文文字
  │ Tokenizer（以訓練集建立詞典，保留最常見的 10,000 個詞）
  │ pad_sequences（統一截斷／補齊為 100 個詞）
  ▼
Embedding（128 維詞向量）
  ▼
Bidirectional LSTM（64 單元，同時讀取前文與後文）
  ▼
Dropout（0.5，降低過擬合）
  ▼
Dense（3 類，softmax）──▶ Positive／Negative／Neutral
```

| 設定 | 值 |
|------|----|
| 損失函數 | `sparse_categorical_crossentropy` |
| 最佳化器 | Adam |
| 訓練回合 | 5 epochs，batch size 32 |

選用雙向 LSTM 是因為情感常取決於前後文（例如否定詞出現在形容詞之前或之後），雙向讀取能同時考慮兩個方向的上下文。

## 實驗結果

| 指標 | 結果 |
|------|------|
| 訓練集準確率（第 5 回合） | 93.84% |
| 驗證集準確率 | 96.74% |

> 以上數字取自 notebook 中保存的先前執行輸出。這份輸出來自較舊版本的程式（輸出裡有目前程式已不再使用的 `input_length` 參數警告，模型摘要也印在訓練之前，目前的程式是訓練後才印），目前的程式尚未重新執行，結果可能有所不同。

## 設備

- Google Colab CPU

## 執行方式

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GaeunHome/BiLSTM_Sentiment-Analysis/blob/main/src/BiLSTM_Sentiment_Analysis.ipynb)

1. 從 Kaggle 下載資料集，依上方「前處理」過濾後存成 `train_filtered_file.csv`、`validation_filtered_file.csv`（需含 `text`、`sentiment` 欄位）
2. 將兩個檔案放到 Google 雲端硬碟 `MyDrive/Colab Notebooks/DataSet/`
3. 以 Colab 開啟 `src/BiLSTM_Sentiment_Analysis.ipynb`，執行時授權掛載雲端硬碟

## 技術資訊

| 項目 | 說明 |
|------|------|
| **語言** | Python |
| **環境** | Jupyter Notebook / Google Colab |
| **套件** | TensorFlow / Keras、pandas、NumPy、scikit-learn |
| **模型** | BiLSTM (雙向長短期記憶網路) |

## 專案結構

```
BiLSTM_Sentiment-Analysis/
├── src/
│   └── BiLSTM_Sentiment_Analysis.ipynb   # Jupyter Notebook 主程式
├── .gitignore
└── README.md
```
