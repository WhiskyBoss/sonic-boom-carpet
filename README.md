# 音爆地毯模擬 Sonic Boom Carpet

超音速音爆地毯與 Mach cutoff 現象的互動模擬。ISA 分層大氣中以聲線追蹤（水平慢度守恆）計算馬赫錐聲線折射、地毯寬度、截止馬赫數 c地面/c高度、側風偏移與示意過壓。

- 單一 `index.html`，零外部相依，zh-Hant UI，行動裝置優先。
- 核心邏輯暴露於 `window.__app`（`machAngleDeg`、`cutoffMach`、`traceRay`、`carpet` 等）。
- 幾何聲學近似／教學模型，非營利教育用途，不可作為飛行規劃或噪音評估依據。
