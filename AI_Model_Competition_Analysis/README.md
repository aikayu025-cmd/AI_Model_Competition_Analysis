# 🧠 中国AI大模型竞争格局分析（AICI系统）

## 🚀 项目简介

本项目基于 GitHub 开源数据，构建中国AI大模型行业竞争力分析系统（AICI），通过数据采集、特征工程与指标建模，对主流大模型公司进行量化评估，并实现可视化分析与交互式展示。

项目将非结构化的 GitHub repository 数据转化为结构化指标体系，用于分析中国AI大模型生态的整体竞争格局。

---

## 🎯 核心目标

- 构建中国AI大模型公司竞争力评估体系（AICI）
- 对 GitHub 数据进行结构化建模与分析
- 对 DeepSeek / Qwen / GLM / Kimi 等模型公司进行对比
- 实现多维度指标评分与排名分析
- 构建可视化分析系统（Streamlit / Notebook）

---

## 📦 项目结构

AI_Model_Competition_Analysis/
│
├── data/
│   ├── raw/
│   │   └── github_repo_info.csv
│   ├── processed/
│   │   ├── clean_repo.csv
│   │   ├── feature_repo.csv
│   │   └── company_aici.csv   ⭐最终输出
│
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_aici_model.ipynb
│   └── 05_visualization.ipynb
│
├── streamlit_app/
│   └── app.py
│
├── figures/
│   ├── ranking.png
│   ├── radar.png
│   └── heatmap.png
│
└── README.md

---

## 🧠 AICI指标体系

### 技术影响力（Tech Score）
- stars
- forks
- watchers

### 开源生态（Open Source Score）
- contributors
- releases

### 增长能力（Growth Score）
- activity_score
- update_pressure

### 社区热度（Community Score）
- engagement_score

---

## 📊 AICI计算公式

AICI = 0.35 × Tech Score  
+ 0.25 × Open Source Score  
+ 0.20 × Growth Score  
+ 0.20 × Community Score  

---

## 🏆 研究对象

- DeepSeek (V3 / R1)
- Qwen (Qwen2.5 / Qwen3)
- GLM (ChatGLM3 / GLM-4)
- Kimi (Kimi-K2)

---

## 📊 可视化分析

- AICI综合排名对比
- 公司能力雷达图
- 指标热力图分析
- 多维度竞争格局展示

---

## 🛠 技术栈

- Python
- Pandas / NumPy
- Scikit-learn
- Matplotlib / Seaborn
- Streamlit
- GitHub API

---

## 🚀 运行方式

### 安装依赖
pip install -r requirements.txt

### 运行Notebook
按顺序运行：
01 → 02 → 03 → 04 → 05

### 启动Streamlit
streamlit run streamlit_app/app.py

---

## 🧠 项目亮点

- 构建AI大模型行业竞争力评分体系（AICI）
- GitHub数据结构化分析
- 多维度竞争力建模
- 完整数据分析 + 可视化 + 产品化闭环
- 可用于实习/求职项目展示

---

## 📌 项目总结

本项目基于真实GitHub数据构建AI行业竞争格局分析系统，实现从数据采集、特征工程、模型构建到可视化展示的完整数据科学流程，用于分析中国AI大模型生态竞争态势。