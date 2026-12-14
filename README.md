# 玻色–愛因斯坦凝聚 Bose–Einstein Condensate

一維諧振阱中 Gross–Pitaevskii 方程基態求解器：虛時間分步傅立葉法（imaginary-time split-step Fourier，N=256 網格、每步重新歸一化），與 Thomas–Fermi 近似密度/化學勢對照。

## 功能
- 交互作用強度 g、阱頻率 ω、虛時間步數滑桿與預設（理想氣體／弱交互／Thomas–Fermi 區）
- 密度 |ψ(x)|²、Thomas–Fermi 拋物線、阱勢疊圖；能量 E(τ) 收斂曲線
- μ、μ_TF、E、峰值密度、均方根寬度、歸一化即時顯示
- 零外部相依、zh-Hant、行動裝置優先；`window.__app` 暴露 `solveGroundState`/`thomasFermi`/`fft` 供測試

## 免責聲明
非營利教育用途之教學模型／示意模擬。一維平均場近似忽略量子漲落、有限溫度與三維效應；Thomas–Fermi 為近似，不應作為實驗設計依據。
