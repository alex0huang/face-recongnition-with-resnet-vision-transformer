# 人脸识别模型架构对比实验

本项目对比了三种不同的人脸识别模型架构的性能：
1. ResNet18 (随机初始化)
2. ResNet18 (ImageNet预训练)
3. Vision Transformer (ViT-B/16, ImageNet预训练)

## 项目结构

```
.
├── project.ipynb              # 主实验代码（Jupyter Notebook）
├── README.md                   # 项目说明文档
├── .gitignore                  # Git忽略文件配置
├── quantitative_comparison.csv  # 量化分析结果表格
├── training_curves.png          # 训练曲线对比图
├── performance_metrics.png      # 性能指标对比图
├── confusion_matrices.png       # 混淆矩阵图
└── confidence_analysis.png      # 预测置信度分析图
```

## 环境要求

- Python 3.7+
- PyTorch 1.12+
- torchvision
- scikit-learn
- matplotlib
- seaborn
- pandas
- tqdm
- PIL (Pillow)

## 安装依赖

```bash
pip install torch torchvision scikit-learn matplotlib seaborn pandas tqdm pillow
```

## 使用方法

1. 打开 `project.ipynb` 文件
2. 按顺序执行所有cell
3. 实验会自动运行三个模型的训练和对比分析

## 实验配置

- **数据集**: 人脸识别数据集（多个人员类别）
- **训练/验证划分**: 80% / 20%
- **Batch Size**: 根据GPU内存自动调整
- **训练轮数**: 30 epochs
- **优化器**: Adam (lr=0.001)
- **学习率调度**: ReduceLROnPlateau

## 输出结果

实验完成后会生成：
- 量化对比表格（CSV格式）
- 训练曲线对比图
- 性能指标对比图
- 混淆矩阵
- 预测置信度分析图

## 模型文件

训练后的最佳模型会保存为：
- `ResNet18_Random_best.pth`
- `ResNet18_Pretrained_best.pth`
- `ViT_Pretrained_best.pth`

**注意**: 模型文件较大，已添加到 `.gitignore` 中，不会上传到GitHub。

## 作者

人脸识别模型对比实验

## 许可证

MIT License

