<div align="center">

# 你好呀，这里是 Sakinge 👋

**从 Web 全栈到嵌入式 —— 喜欢把想法做成能真正跑起来的东西**

[![Email](https://img.shields.io/badge/Email-sakinga%40foxmail.com-EA4335?style=flat-square&logo=mail.ru&logoColor=white)](mailto:sakinga@foxmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-Sakinge-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Sakinge)

</div>

---

## 项目

> 前四个是完整项目（可运行 / 可打开 / 有实物），后三个是实验与复现记录。

### 🧠 AI 应用 · [AI 智能错题批改与学情分析平台](https://github.com/Sakinge/smart-wrongbook-grading)

上传一份 PDF / Word 作业，DeepSeek 自动提取题目、逐题批改评分、归集错题本，并生成学情分析报告。
一个完整的 Web 应用：6 个功能模块、25 个 REST 接口、47 项端到端自动检查。

`Flask` `SQLite` `DeepSeek API` `Chart.js` `Jinja2`

### 🧩 硬件 · [STM32 最小系统板 + 血氧检测模块](https://github.com/Sakinge/stm32-minimum-system-board)

立创 EDA 完成的两块板：STM32F103C8T6 最小系统板（9 个功能模块）+ MAX30102 血氧检测小板
（独立 1.8V 供电 + MOS 电平转换）。双层板、DRC 0 错误，**工程源文件随仓库提供**，可直接导入修改。

`立创 EDA` `PCB 设计` `MAX30102` `硬件设计`

### 🌿 应用 · [PlantVision Studio 植物识别工作台](https://github.com/Sakinge/plant-vision-studio)

一个 Flask 服务、两个识别引擎，**同一个识别页可切换**：PlantNet 云端物种识别 / YOLOv8 本地目标检测（没配 Key 也能用）。
前端是 5 页单页应用，含 10+ 个 Chart.js 图表、识别历史与数据统计。
**已上线：<https://plant.sakinge.com>**（自有域名 + Nginx + Let's Encrypt，线上为云端识别版）。

`Flask` `YOLOv8` `PlantNet API` `Chart.js`

### 🔌 嵌入式 · [基于 STM32 的智能中药材储存柜](https://github.com/Sakinge/stm32-smart-herb-cabinet)

课程小组项目（5 人，本人任组长）。STM32F103 实现四季温湿度模拟：4 组数码管动态扫描、
12 颗三色灯三级指示、按键交互、安全期倒计时与独立看门狗，有完整实物演示视频。

`STM32` `C` `Keil MDK` `标准外设库`

### 📈 时序预测 · [基于 iTransformer 的 PWV 预测](https://github.com/Sakinge/pwv-forecast-itransformer)

用 iTransformer（ICLR 2024）做可降水量的多步预测，独立完成 5 组对照实验与 5 次训练。
最优配置 MAE 0.0667 / MSE 0.0088，含完整指标、预测曲线与绘图脚本。

`PyTorch` `iTransformer` `Time Series`

### 👁️ 计算机视觉 · [YOLOv5 单类人形检测复现](https://github.com/Sakinge/yolov5-person-detection-repro)

复现单类（person）检测工程：100 轮训练、mAP@0.5 = 0.814，并自己写了一版网页 Demo 用 Apifox 联调。
仓库只收录复现过程中的个人产出，不含上游代码与数据集。

`PyTorch` `YOLOv5` `Flask` `Apifox`

### 🚗 强化学习 · [DQN 玩 CarRacing](https://github.com/Sakinge/dqn-car-racing-lab)

用 DQN / DDQN 训练智能体玩 Gymnasium 的 CarRacing-v2。
自己修复了 FrameStack 负步长与绘图后端两处兼容性问题，独立训练出 100k / 200k 步的检查点。

`PyTorch` `DQN` `Gymnasium` `Box2D`

---

## 技术栈

| 分类 | 技术 |
|---|---|
| 语言 | Python · C · JavaScript · SQL |
| 后端 | Flask · SQLAlchemy · RESTful API · waitress |
| 前端 | Jinja2 · 原生 JS · Chart.js |
| AI / ML | PyTorch · YOLOv5 · iTransformer · DQN/DDQN · DeepSeek API |
| 嵌入式 | STM32F103 · 标准外设库 · Keil MDK · GPIO / 定时器 / 看门狗 |
| 工具 | Git · Conda · Apifox · Linux |

---

## 联系

- 📮 邮箱：**sakinga@foxmail.com**
- 💻 GitHub：**[@Sakinge](https://github.com/Sakinge)**

<sub>这里列出的每个项目都能在仓库里找到代码、训练结果或实物演示 —— 欢迎点开看看。</sub>
