# NLP 学习记录

这个仓库用于记录我学习自然语言处理（NLP）的过程，包括：

- 分词与词典构建
- 词袋模型（Bag of Words）
- N-gram 语言模型
- TF / TF-IDF 特征
- 文本分类基础
- 词典与停用词整理

## 学习目标

1. 掌握 NLP 经典文本表示方法（BOW、N-gram、TF-IDF）。
1. 能独立完成中文文本预处理流程（清洗、分词、停用词过滤、自定义词典）。
1. 完成一个可复现的文本分类基础实验。
1. 形成持续更新的学习笔记与实验记录。

## 项目结构

```text
NLP/
├── 词袋.ipynb                # 词袋模型实验
├── N-gram.ipynb             # N-gram 实验
├── tf.ipynb                 # TF / TF-IDF 相关实验
├── 结巴.ipynb               # 结巴分词与用户词典实验
├── 文本分类.ipynb           # 文本分类实验
├── 知识图谱/
│   └── 1.ipynb              # 知识图谱方向尝试
├── main.py                  # Python 脚本入口（可扩展）
├── input.txt                # 输入语料
├── output.txt               # 输出结果
├── hello.txt / mb.txt       # 练习数据
├── dict.txt                 # 词典
├── userdict.txt             # 用户词典
├── MobilePhone_Userdict.txt # 手机领域用户词典
├── stopwords.txt            # 停用词表 1
├── stopwords2.txt           # 停用词表 2
├── tags.txt                 # 标签/类别信息
└── 123.xml                  # XML 格式样例数据
```

## 学习进度（持续更新）

- 2026-04-01
  - 模块：仓库初始化
  - 内容：整理学习文件，建立 README 学习记录框架
  - 结果/收获：明确了后续记录方式
  - 待改进：增加每次实验的量化指标

> 记录建议：每次学习后，补充 1 行进度，保持可追踪。

## 各模块笔记模板

### 1) 分词（结巴）

- 使用文件：`结巴.ipynb`
- 关键点：
  - 精确模式 / 全模式 / 搜索引擎模式差异
  - 用户词典（`userdict.txt`、`MobilePhone_Userdict.txt`）对结果的影响
  - 停用词过滤（`stopwords.txt`、`stopwords2.txt`）
- 输出建议：分词前后样例对比 + OOV（未登录词）案例

### 2) 词袋模型（BOW）

- 使用文件：`词袋.ipynb`
- 关键点：
  - 词表构建方式
  - 向量维度与稀疏性
  - 高频词和噪声词处理

### 3) N-gram

- 使用文件：`N-gram.ipynb`
- 关键点：
  - Unigram / Bigram / Trigram 区别
  - 数据稀疏与平滑问题（可后续补充）
  - 不同 n 值对效果的影响

### 4) TF / TF-IDF

- 使用文件：`tf.ipynb`
- 关键点：
  - TF 与 TF-IDF 的直观差别
  - 稀有词与区分性
  - 可视化 top-k 关键词

### 5) 文本分类

- 使用文件：`文本分类.ipynb`
- 关键点：
  - 数据集切分（训练/验证/测试）
  - 特征工程（BOW / TF-IDF）
  - 基线模型与评估指标（Accuracy、Precision、Recall、F1）

## 快速开始

1. 安装依赖（建议使用虚拟环境）：

```bash
pip install jieba scikit-learn pandas numpy matplotlib jupyter
```

1. 启动 Notebook：

```bash
jupyter notebook
```

1. 按顺序学习建议：

- `结巴.ipynb`
- `词袋.ipynb`
- `N-gram.ipynb`
- `tf.ipynb`
- `文本分类.ipynb`

## 后续计划

- [ ] 增加统一的数据预处理脚本（清洗、分词、停用词过滤）
- [ ] 给文本分类实验补充混淆矩阵和分类报告
- [ ] 比较不同特征（BOW、TF-IDF、N-gram）对分类效果的影响
- [ ] 将关键结论沉淀到独立学习笔记

## 学习反思（每周更新）

- 本周最重要收获：
- 遇到的主要问题：
- 下周计划：
