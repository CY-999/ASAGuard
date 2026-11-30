# Experimental Setup

## Data Preparation

按配置中的 `dataset.data_dir` 准备本地数据，默认根目录为 `data/`。CIFAR-10 和 CIFAR-100 使用 torchvision 解压后的 `cifar-10-batches-py/` 和 `cifar-100-python/`。Tiny-ImageNet 使用以下布局。

```text
data/tiny-imagenet-200/
├── train/<wnid>/images/
├── val/images/
├── val/val_annotations.txt
└── wnids.txt
```

默认从干净训练集按类别分层预留 256 个服务端参考样本，再将其余样本划分给客户端。参考集种子默认沿用训练种子。比较同一实验设置下的防御时，保持训练数据、参考集划分、攻击配置与种子一致。

## Experiment Protocol

| Dataset | Model | Communication Rounds |
| --- | --- | ---: |
| CIFAR-10 | `resnet18_cifar` | 200 |
| CIFAR-100 | `resnet18_cifar` | 300 |
| Tiny-ImageNet | `resnet18_tiny` | 300 |

模型从头训练。正式配置采用 Dirichlet 非独立同分布划分（$\alpha=0.5$），默认种子为 123。联邦包含 100 个客户端，每轮采样 10 个，每次本地训练 2 个 epoch。攻击配置设定全局恶意客户端数为 10，投毒比例参数 `attack.poison_ratio` 为 0.5。Multi-Krum 和 Trimmed Mean 的每轮拜占庭数参数均为 2。各攻击的配置见[实验模板](../configs/experiments/)。

## Configuration and Evaluation

选择数据集、攻击及防御即可[预览或执行单组实验](../README.md#installation--usage)。省略攻击与防御参数可预览指定数据集的全部 28 个组合。`--run` 要求显式指定数据集、攻击和防御。使用 `--seed` 指定独立重复所需的种子。

```bash
python scripts/run_main_experiments.py --dataset cifar10 --dry-run
python scripts/run_sanity_matrix.py --attack dba --defense asaguard --dry-run
```

调试矩阵为合成数据生成短程连通性检查命令。正式实验报告干净测试集准确率（ACC）和后门攻击成功率（ASR）。ASR 在原始标签非目标类的测试样本上施加评估触发变换，并统计模型预测为目标类的比例。
