import tkinter as tk
from tkinter import filedialog, messagebox


def main():
    data = [
        ("中國", 175.7, "#94A3B8"),
        ("南韓", 175.5, "#64748B"),
        ("台灣", 173.5, "#2563EB"),
        ("日本", 172.1, "#94A3B8"),
    ]

    width, height = 760, 480
    pad_left, pad_right, pad_top, pad_bottom = 110, 80, 90, 80
    min_val, max_val = 170.0, 177.0

    root = tk.Tk()
    root.title("東亞鄰國 19 歲男性平均身高比較 (cm)")
    root.resizable(False, False)

    canvas = tk.Canvas(root, width=width, height=height, bg="#FFFFFF", highlightthickness=0)
    canvas.pack()

    # 標題與副標
    canvas.create_text(
        width // 2, 32,
        text="東亞鄰國 19 歲男性平均身高比較 (cm)",
        font=("Microsoft JhengHei", 18, "bold"),
        fill="#0F172A",
    )
    canvas.create_text(
        width // 2, 58,
        text="資料來源：全球 19 歲平均身高統計與台灣兒少生長報告（基準軸起點：170.0 cm）",
        font=("Microsoft JhengHei", 10),
        fill="#64748B",
    )

    plot_w = width - pad_left - pad_right
    plot_h = height - pad_top - pad_bottom
    baseline_y = pad_top + plot_h

    # Y 軸刻度與格線
    for tick in [170, 171, 172, 173, 174, 175, 176, 177]:
        ratio = (tick - min_val) / (max_val - min_val)
        y = baseline_y - ratio * plot_h
        canvas.create_line(pad_left, y, width - pad_right, y, fill="#E2E8F0", dash=(3, 3))
        canvas.create_text(
            pad_left - 12, y,
            text=f"{tick:.1f}",
            anchor="e",
            font=("Arial", 10),
            fill="#475569",
        )

    # X 軸與 Y 軸線
    canvas.create_line(pad_left, pad_top, pad_left, baseline_y, fill="#334155", width=2)
    canvas.create_line(pad_left, baseline_y, width - pad_right, baseline_y, fill="#334155", width=2)
    canvas.create_text(28, pad_top + plot_h // 2, text="身高 (cm)", angle=90, font=("Microsoft JhengHei", 11, "bold"), fill="#1E293B")

    # 繪製長條
    n = len(data)
    slot_w = plot_w / n
    bar_w = slot_w * 0.48

    for idx, (label, val, color) in enumerate(data):
        cx = pad_left + slot_w * (idx + 0.5)
        x0 = cx - bar_w / 2
        x1 = cx + bar_w / 2
        ratio = max(0.0, (val - min_val) / (max_val - min_val))
        y0 = baseline_y - ratio * plot_h

        canvas.create_rectangle(x0, y0, x1, baseline_y, fill=color, outline="")
        canvas.create_text(
            cx, y0 - 12,
            text=f"{val:.1f} cm",
            font=("Arial", 11, "bold"),
            fill="#0F172A",
        )
        canvas.create_text(
            cx, baseline_y + 22,
            text=label,
            font=("Microsoft JhengHei", 12, "bold" if label == "台灣" else "normal"),
            fill="#2563EB" if label == "台灣" else "#1E293B",
        )

    def save_eps():
        file_path = filedialog.asksaveasfilename(
            defaultextension=".eps",
            filetypes=[("Encapsulated PostScript", "*.eps"), ("All files", "*.*")],
            initialfile="east_asia_male_height.eps",
        )
        if file_path:
            canvas.postscript(file=file_path, colormode="color")
            messagebox.showinfo("完成", f"已儲存至：\n{file_path}")

    btn_frame = tk.Frame(root, bg="#F8FAFC", pady=8)
    btn_frame.pack(fill="x")
    tk.Button(
        btn_frame,
        text="匯出向量檔 (.eps)",
        command=save_eps,
        font=("Microsoft JhengHei", 10),
        padx=12,
        pady=4,
    ).pack()

    root.mainloop()


if __name__ == "__main__":
    main()
