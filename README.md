<h1 align="center">曹桂硕 · Guishuo Cao</h1>

<p align="center">
  AI 本科 · 2026 届 · 求职方向：算法 / 机器学习 / 数据分析 · 深圳<br>
  <a href="mailto:cgs2522769506@163.com">cgs2522769506@163.com</a> · <a href="https://github.com/Yasasii177">GitHub</a>
</p>

---

## 项目

### 🚗 AI Guardian · 驾驶疲劳监测

基于 YOLOv5 的实时目标检测桌面应用，用 PyQt5 做界面，面向驾驶场景的疲劳状态辅助监测。

- 图片与 `.mp4` 视频推理，绘制检测框、类别与置信度
- 视频模式实时统计各类目标数量
- 训练脚本、推理封装与桌面入口分层组织

`YOLOv5` `PyTorch` `OpenCV` `PyQt5` · [源码](https://github.com/Yasasii177/ai-guardian)

### 🧮 shuqiyuan · 多路线数学推理智能体

面向数学竞赛与自动评测的多路线推理智能体，获**揭榜挂帅挑战杯一等奖**。

- 多条独立推理路线 + 候选答案聚合 + 投票 / 裁决
- 负责 CandidateAggregator、FinalResultBuilder 与 Trace / 日志脱敏
- 候选归一化、重复合并与低置信度兜底，结构化 trace 便于定位错误

`Python` `LLM 编排` `SymPy` `Z3` · [源码](https://github.com/Yasasii177/tiaozhanbei)

### 🖼️ ResNet-18 vs ViT on CIFAR-10

在同一数据划分、训练轮次与评测协议下，从零训练 CNN 与 ViT 的受控对比。

- ResNet-18 **91.24%** vs ViT-Small **72.47%**
- 参数量 11.2M vs 21.7M，训练时间约 42 min vs 121 min（RTX 4050）
- 固定随机种子与确定性 cuDNN，结果可复现

`PyTorch` `timm` · [源码](https://github.com/Yasasii177/resnet18-vs-vit-cifar10)

### 📊 Data Mining · UCI 数据集分析

两个 UCI 数据集的探索性分析与建模。

- 公寓租金数据：K-Means 聚类（k = 5），Davies–Bouldin = 0.719
- 学生学业数据：特征画像 + 线性回归 baseline（MSE = 0.818）

`pandas` `scikit-learn` `matplotlib` · [源码](https://github.com/Yasasii177/data-mining-coursework)

### 📄 PDF to JPG

把 PDF 每一页批量转换为 JPG / PNG 的 Windows 桌面工具。

- 多文件批量转换，DPI 可在 72–3000 之间调整
- 后台线程执行，逐页进度与耗时统计
- 提供 PyInstaller 打包配置与 Release 可执行文件

`Tkinter` `PyMuPDF` · [源码](https://github.com/Yasasii177/pdf-to-jpg)

---

## 技术栈

`Python` `PyTorch` `TensorFlow` `Transformer` `YOLOv5` `OpenCV` `PaddlePaddle` `PaddleSpeech` `TensorRT` `Flask` `scikit-learn` `pandas` `SQL`

## 教育与经历

- 华南师范大学 · 人工智能 · 2021.09 – 2026.06
- 论文《Research and Application of Dialogue System Based on ChatGLM3-6B》，收录于 SPIE
- 实习：TCL 数据测试组 · 深圳华强 语音克隆算法

> 正在寻找 2026 届 AI 算法 / 机器学习 / 数据分析岗位，欢迎联系。
