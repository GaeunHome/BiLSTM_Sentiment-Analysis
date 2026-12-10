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
  │ Tokenizer（以訓練集建立詞典，num_words=10000：保留最常見的 9,999 個詞，0 留給補齊）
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

> 以上數字取自 notebook 中保存的先前執行輸出。這份輸出來自較舊版本的程式（輸出裡有目前程式已不再使用的 `input_length` 參數警告，模型摘要也印在訓練之前，目前的程式是訓練後才印），目前的程式在 2026-12-10 用 `requirements.txt` 的版本於本機（Apple Silicon CPU）重跑一次：訓練集第 5 回合 93.40%、驗證集 95.89%；程式沒有固定亂數種子，每次結果會有些差異。
>
> 驗證集準確率比訓練集高，是因為這份資料集的驗證集與訓練集重疊：過濾後驗證集的 828 則推文，同一個 `id` 都出現在訓練集裡（約一半文字完全相同）。所以驗證集準確率會偏高，不代表模型對沒看過的推文的表現。

## 設備

- Google Colab CPU

## 執行方式

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/GaeunHome/BiLSTM_Sentiment-Analysis/blob/main/src/BiLSTM_Sentiment_Analysis.ipynb)

1. 從 Kaggle 下載資料集，依上方「前處理」過濾後存成 `train_filtered_file.csv`、`validation_filtered_file.csv`（需含 `text`、`sentiment` 欄位）。Kaggle 的 CSV 沒有標題列，欄位依序是 id、entity、sentiment、text，可以用下面這段過濾：

   ```python
   import pandas as pd

   cols = ['id', 'entity', 'sentiment', 'text']
   for src, dst in [('twitter_training.csv', 'train_filtered_file.csv'),
                    ('twitter_validation.csv', 'validation_filtered_file.csv')]:
       df = pd.read_csv(src, header=None, names=cols)
       df[df['sentiment'] != 'Irrelevant'].to_csv(dst, index=False)
   ```

2. 放資料並執行，Colab 或本機擇一：
   - **Colab**：將兩個檔案放到 Google 雲端硬碟 `MyDrive/Colab Notebooks/DataSet/`，以 Colab 開啟 `src/BiLSTM_Sentiment_Analysis.ipynb`，執行時授權掛載雲端硬碟
   - **本機**：建立 `src/DataSet/` 資料夾並放入兩個檔案，`pip install -r requirements.txt` 後用 Jupyter 開啟 `src/BiLSTM_Sentiment_Analysis.ipynb` 執行（不在 Colab 時會自動改讀這個資料夾）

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
│   ├── BiLSTM_Sentiment_Analysis.ipynb   # Jupyter Notebook 主程式
│   └── DataSet/                          # 本機執行時自己建立，放資料集（不上傳）
├── requirements.txt                      # 本機執行用的套件
├── .gitignore
└── README.md
```
