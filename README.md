# 兒童睡眠與身高關聯

## 研究問題

兒童的就寢時間與夜間睡眠時數，和生長激素分泌效率以及成為高個子的機率有什麼關係？

## 資料集說明

這份小型彙整資料集包含就寢時間區間、對應的夜間生長激素分泌效率 (%)，以及不同睡眠時數成為 3 歲高個子（≥ P75）的勝算比 (aOR)。資料整理自公開研究文獻（Kawai et al., 2025, *JCEM*）與生理節律衛教資料。

## 使用的 Python 工具

- Python
- pandas
- matplotlib

## 分析結果

### 圖一：不同就寢時間對應之生長激素分泌效率 (%)

![不同就寢時間對應之生長激素分泌效率](images/figure1_bedtime_gh.png)

```mermaid
xychart-beta
    title "不同就寢時間對應之生長激素分泌效率 (%)"
    x-axis ["21:00-21:30", "22:00-22:30", "23:00-23:30", "00:00以後"]
    y-axis "生長激素分泌效率 (%)" 0 --> 110
    bar [100, 82.5, 55, 35]
```

### 圖二：夜間連續睡眠時數與 3 歲成為高個子（≥ P75）勝算比

![夜間連續睡眠時數與成為高個子勝算比](images/figure2_sleep_height_aor.png)

```mermaid
xychart-beta
    title "夜間連續睡眠時數 vs. 成為高個子勝算比 (aOR)"
    x-axis ["≤9.0小時", "9.5-10.0小時", "10.5-11.0小時", "≥11.5小時"]
    y-axis "調整後勝算比 (aOR)" 0.9 --> 1.3
    bar [1.00, 1.09, 1.09, 1.25]
```

## 我能解釋的三段程式碼

### 1. 讀取 CSV 檔案

```python
df = pd.read_csv('data/sleep_height_summary.csv')
```

這行會讀取 CSV 檔案，並把表格存成名為 `df` 的 pandas DataFrame。

### 2. 計算平均值

```python
df['GH_Efficiency'].mean()
```

這行會選出 `GH_Efficiency` 欄位並計算它的平均值。

### 3. 繪製長條圖

```python
plt.bar(df['Bedtime'], df['GH_Efficiency'])
```

這行會畫出長條圖，把就寢時間放在 X 軸，生長激素分泌效率放在 Y 軸。

## 我如何使用生成式 AI

我原本把含 `<script>` 的 HTML 貼進 GitHub，結果只顯示程式碼。詢問 AI 後，我了解 GitHub 不會執行 Markdown 裡的 JavaScript，並學會改用 Mermaid `xychart-beta` 或直接匯出 PNG 圖片放進 `images/`。

## 我的學習心得

我學會如何讀取 CSV 檔案、計算簡單統計、繪製圖表、整理 GitHub 儲存庫，以及用自己的話解釋 Python 程式碼。

## 筆記本連結

[開啟 Jupyter 筆記本](notebook/project.ipynb)

## 我的 Colab 筆記本

繳交的筆記本也可以在這裡檢視：

[開啟我的 Colab 筆記本](貼上你的Colab公開連結)

> 請記得將 Google Drive 共用設定改為 **知道連結的任何人 → 檢視者**，老師才能順利開啟筆記本。


