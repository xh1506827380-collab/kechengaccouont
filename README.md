# 基于机器学习的世界冰川分布、变化与风险评估

本仓库为机器学习课程报告配套代码与报告文件。

## 文件结构

```text
.
├─ code/
│  └─ wgi_G_v1.2.ipynb
├─ report/
│  └─ 课程报告.docx
├─ README.md
└─ .gitignore
```

## 数据说明

本研究使用 World Glacier Inventory (WGI) 数据。由于本地数据文件均超过 25 MB，按课程要求不直接上传至 GitHub，而应上传至 Zenodo，并在此处补充 Zenodo DOI 或下载链接。

待补充：

- Zenodo DOI:
- Zenodo record URL:

## 复现实验

1. 下载或解压 WGI 数据文件。
2. 将数据文件放入 notebook 中设定的数据路径。
3. 运行 `code/wgi_G_v1.2.ipynb`。
4. 查看输出图表、聚类结果、回归模型指标和风险评估结果。

## 主要方法

报告使用 PCA、K-Means、GMM、随机森林、XGBoost、Isolation Forest、LOF 和稳健椭圆包络等方法，对全球冰川目录数据进行探索性分析、面积预测与异常风险筛查。
