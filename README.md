<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <title>東亞鄰國 19 歲男性平均身高比較 (cm)</title>
  <style>
    body { font-family: "Microsoft JhengHei", Arial, sans-serif; background: #f8fafc; margin: 0; padding: 32px; display: flex; justify-content: center; }
    .card { background: #fff; border-radius: 12px; box-shadow: 0 4px 20px rgba(0,0,0,0.08); padding: 24px 32px; max-width: 820px; width: 100%; }
    h1 { margin: 0 0 6px; font-size: 20px; color: #0f172a; }
    p { margin: 0 0 20px; font-size: 13px; color: #64748b; }
    svg { width: 100%; height: auto; display: block; }
  </style>
</head>
<body>
  <div class="card">
    <h1>東亞鄰國 19 歲男性平均身高比較 (cm)</h1>
    <p>基準軸起點：170.0 cm｜藍色標示為台灣</p>
    <svg id="chart" viewBox="0 0 760 430"></svg>
  </div>
  <script>
    const data = [
      { label: "中國", val: 175.7, color: "#94a3b8" },
      { label: "南韓", val: 175.5, color: "#64748b" },
      { label: "台灣", val: 173.5, color: "#2563eb" },
      { label: "日本", val: 172.1, color: "#94a3b8" }
    ];
    const svg = document.getElementById("chart");
    const ns = "http://www.w3.org/2000/svg";
    const W = 760, H = 430, L = 80, R = 40, T = 30, B = 60;
    const plotW = W - L - R, plotH = H - T - B;
    const minV = 170, maxV = 177, baseY = T + plotH;

    const add = (tag, attrs, text) => {
      const el = document.createElementNS(ns, tag);
      for (const [k, v] of Object.entries(attrs)) el.setAttribute(k, v);
      if (text !== undefined) el.textContent = text;
      svg.appendChild(el);
      return el;
    };

    for (let t = 170; t <= 177; t++) {
      const y = baseY - ((t - minV) / (maxV - minV)) * plotH;
      add("line", { x1: L, y1: y, x2: W - R, y2: y, stroke: "#e2e8f0", "stroke-dasharray": "4,4" });
      add("text", { x: L - 10, y: y + 4, "text-anchor": "end", "font-size": "12", fill: "#475569" }, t.toFixed(1));
    }
    add("line", { x1: L, y1: T, x2: L, y2: baseY, stroke: "#334155", "stroke-width": "2" });
    add("line", { x1: L, y1: baseY, x2: W - R, y2: baseY, stroke: "#334155", "stroke-width": "2" });

    const slot = plotW / data.length, bw = slot * 0.45;
    data.forEach((d, i) => {
      const cx = L + slot * (i + 0.5);
      const bh = ((d.val - minV) / (maxV - minV)) * plotH;
      const y0 = baseY - bh;
      add("rect", { x: cx - bw / 2, y: y0, width: bw, height: bh, fill: d.color, rx: "4" });
      add("text", { x: cx, y: y0 - 8, "text-anchor": "middle", "font-size": "13", "font-weight": "bold", fill: "#0f172a" }, `${d.val.toFixed(1)} cm`);
      add("text", { x: cx, y: baseY + 24, "text-anchor": "middle", "font-size": "14", "font-weight": d.label === "台灣" ? "bold" : "normal", fill: d.label === "台灣" ? "#2563eb" : "#1e293b" }, d.label);
    });
  </script>
</body>
</html>
