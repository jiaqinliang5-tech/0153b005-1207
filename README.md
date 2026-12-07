import matplotlib.pyplot as plt
from matplotlib import font_manager


def set_chinese_font():
    """自動尋找系統可用的中文字型，避免圖表中文顯示為方框。"""
    candidates = [
        "Microsoft JhengHei",
        "PingFang TC",
        "Noto Sans CJK TC",
        "WenQuanYi Zen Hei",
        "Arial Unicode MS",
    ]
    available_fonts = {f.name for f in font_manager.fontManager.ttflist}
    for name in candidates:
        if name in available_fonts:
            plt.rcParams["font.sans-serif"] = [name]
            break
    plt.rcParams["axes.unicode_minus"] = False


def main():
    set_chinese_font()

    # 台灣 1–3 歲幼兒晚上 10 點後就寢比例（%）
    groups = ["1歲幼兒", "2歲幼兒", "3歲幼兒", "3歲(睡眠不足組)"]
    bedtime_after_22_pct = [48.3, 54.3, 57.8, 73.7]

    fig, ax = plt.subplots(figsize=(8, 5), dpi=150)

    # 繪製折線與資料點
    ax.plot(
        groups,
        bedtime_after_22_pct,
        marker="o",
        linewidth=2.5,
        markersize=8,
        color="#2563EB",
        label="晚於 22:00 就寢比例 (%)",
    )

    # 標示每個資料點的數值
    for x, y in zip(groups, bedtime_after_22_pct):
        ax.annotate(
            f"{y:.1f}%",
            xy=(x, y),
            xytext=(0, 10),
            textcoords="offset points",
            ha="center",
            fontsize=10,
            fontweight="bold",
            color="#1E293B",
        )

    ax.set_title(
        "台灣 1–3 歲幼兒晚上 10 點後就寢比例 (%)",
        fontsize=14,
        fontweight="bold",
        pad=14,
    )
    ax.set_xlabel("幼兒年齡／組別", fontsize=11)
    ax.set_ylabel("比例 (%)", fontsize=11)
    ax.set_ylim(0, 90)
    ax.grid(axis="y", linestyle="--", alpha=0.4)
    ax.legend(loc="upper left")

    plt.tight_layout()
    plt.savefig("taiwan_toddler_late_bedtime.png")
    print("圖表已儲存為 taiwan_toddler_late_bedtime.png")


if __name__ == "__main__":
    main()
