# 兒童睡眠與身高關聯

## 研究問題

兒童的就寢時段與夜間睡眠長度，會不會透過生長激素的分泌節律，影響之後的身高表現？

## 資料集說明

整理就寢時段對應的生長激素分泌效率（示意數據，供課程視覺化）、台灣 1–3 歲幼兒晚睡比例對照，以及 Kawai et al. (2025) *JCEM* 世代研究中的夜間睡眠時數與身高勝算比（aOR）。

## 使用的 Python 工具

- Python
- pandas
- matplotlib

## 分析結果

### 圖一：就寢時間與生長激素脈衝效率



```mermaid
xychart-beta
    title "就寢時間與生長激素脈衝效率 (%)"
    x-axis ["21:00-21:30", "22:00-22:30", "23:00-23:30", "00:00以後"]
    y-axis "分泌效率 (%)" 0 --> 110
    bar [100, 82.5, 55, 35]
```

### 圖二：台灣 1–3 歲幼兒晚上 10 點後就寢比例



```mermaid
xychart-beta
    title "台灣 1–3 歲幼兒晚睡比例 (%)"
    x-axis ["1歲", "2歲", "3歲", "3歲(睡眠不足)"]
    y-axis "比例 (%)" 0 --> 85
    bar [48.3, 54.3, 57.8, 73.7]
```

## 我能解釋的三段程式碼

### 1. 載入彙整表

```python
loaded_gh = pd.read_csv("data/gh_sleep_summary.csv")
```



### 2. 算平均效率

```python
round(loaded_gh["gh_pulse_rate"].mean(), 2)
```

抓出 `gh_pulse_rate` 這欄算平均，留到小數點後兩位。

### 3. 畫折線圖看趨勢

```python
ax.plot(loaded_gh["bedtime_slot"], loaded_gh["gh_pulse_rate"], marker="o", linewidth=2)
```

用折線把各個就寢時段連起來，比較早睡跟晚睡的差距。

## 我如何使用生成式 AI

一開始我把含 `<script>` 的 HTML 貼上 GitHub，結果只看到原始碼。問過 AI 之後才搞清楚 GitHub 不會跑 Markdown 裡的 JavaScript，後來改用 Mermaid 搭配匯出到 `images/` 的圖檔，也順便把圖表與程式改寫成自己的版本。

## 我的學習心得

這次最收穫的是把資料清理、畫圖跟檔案路徑對齊串起來，也學會用自己的話講清楚每一段程式在做什麼。

## 筆記本連結

- [Google Colab 公開連結]([貼上你的Colab公開連結](https://colab.research.google.com/drive/1njEI27svwjPdl8Q2-9HW9UfErzYqSHo5?usp=sharing))





