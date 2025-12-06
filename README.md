[English](#english) | [中文](#chinese)

<a name="english"></a>
# Face Recognition Model Architecture Comparison

This project compares the performance of three different face recognition model architectures:
1. **ResNet18** (Random Initialization)
2. **ResNet18** (ImageNet Pre-trained)
3. **Vision Transformer** (ViT-B/16, ImageNet Pre-trained)

## Project Structure

```
.
├── project.ipynb              # Main experiment code (Jupyter Notebook)
├── README.md                  # Project documentation
├── .gitignore                 # Git ignore configuration
├── quantitative_comparison.csv  # Quantitative analysis results table
├── training_curves.png          # Training curves comparison plot
├── performance_metrics.png      # Performance metrics comparison plot
├── confusion_matrices.png       # Confusion matrices plot
└── confidence_analysis.png      # Prediction confidence analysis plot
```

## Requirements

- Python 3.7+
- PyTorch 1.12+
- torchvision
- scikit-learn
- matplotlib
- seaborn
- pandas
- tqdm
- PIL (Pillow)

## Installation

```bash
pip install torch torchvision scikit-learn matplotlib seaborn pandas tqdm pillow
```

## Usage

1. Open the `project.ipynb` file.
2. Execute all cells in order.
3. The experiment will automatically run the training and comparative analysis for all three models.

## Experiment Configuration

- **Dataset**: Face recognition dataset (multiple person classes)
- **Train/Val Split**: 80% / 20%
- **Batch Size**: Automatically adjusted based on GPU memory
- **Epochs**: 30
- **Optimizer**: Adam (lr=0.001)
- **LR Scheduler**: ReduceLROnPlateau

## Results

Upon completion, the experiment generates:
- Quantitative comparison table (CSV format)
- Training curves comparison plot
- Performance metrics comparison plot
- Confusion matrices
- Prediction confidence analysis plot

## Model Files

The best models from training are saved as:
- `ResNet18_Random_best.pth`
- `ResNet18_Pretrained_best.pth`
- `ViT_Pretrained_best.pth`

**Note**: Model files are large and have been added to `.gitignore`. They will not be uploaded to GitHub.

## License

MIT License

---

<a name="chinese"></a>
# 人脸识别模型架构对比实验

本项目对比了三种不同的人脸识别模型架构的性能：
1. **ResNet18** (随机初始化)
2. **ResNet18** (ImageNet预训练)
3. **Vision Transformer** (ViT-B/16, ImageNet预训练)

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

## 许可证

MIT License
