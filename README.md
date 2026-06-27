# 二手车价格预测——阿里天池大数据竞赛

团队项目（第3组）| 排名前 8.16%（2844/约35000）

## 项目概述

基于二手车交易平台15万条数据进行回归预测。负责数据预处理与特征工程，使用LightGBM + CatBoost双模型5折交叉验证加权融合。

## 数据来源

阿里天池二手车价格预测赛题，约15万条训练数据。本仓库包含代码及预测结果。

## 技术栈

- **数据处理**: pandas、numpy
- **模型**: LightGBM、CatBoost
- **特征工程**: 目标编码（Target Encoding）、特征交叉、相关性分析
- **验证策略**: 5折交叉验证

## 特征工程

- 缺失值处理（众数填充）
- 异常值处理（power截断）
- 日期特征衍生（car_age、reg_year等）
- 目标编码处理高基数类别变量
- 特征交叉（power×car_age、power×kilometer）
- 相关性分析筛选关键特征

## 模型效果

LightGBM + CatBoost 双模型加权融合，最终排名 **2844/约35000（前 8.16%）**

## 项目结构

```
├── 分析程序集.ipynb   # 完整分析流程
├── 结果数据集.csv     # 预测结果
├── requirements.txt   # 依赖包
└── README.md
```

## 运行方式

```bash
pip install -r requirements.txt
jupyter notebook 分析程序集.ipynb
```
