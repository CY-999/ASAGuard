# ASAGuard: Association-Safe Aggregation for Federated Backdoor Defense

ASAGuard 是面向视觉分类联邦学习的服务端后门防御方法。它利用干净参考样本估计对触发器–目标类别关联敏感的参数方向，并在聚合前投影客户端更新，移除更新在这些方向上的分量。

## Methodology

1. **Counterfactual Probe Bank** 从服务端参考样本构造干净输入与触发输入的反事实探针对，为每对输入指定同一目标类别。
2. **Backdoor-Sensitive Subspace Estimator** 在当前全局模型上计算两种输入的目标类别间隔梯度之差，并从这些方向估计低维正交基 $U_t$。
3. **Association-Safe Projection Aggregator** 将每个客户端更新投影至该子空间的正交补，即 $\Delta_i^\perp = \Delta_i - U_t(U_t^\top \Delta_i)$，再将投影后更新的算术平均加到全局模型。

服务端在客户端划分及投毒前从干净训练集预留参考数据。相同数据配置和种子下，各防御使用相同的剩余训练样本参与客户端划分。测试集仅用于评估。详见[方法说明](docs/ASAGuard.md)。

## Repository Structure

| 路径 | 内容 |
| --- | --- |
| [`src/asaguard/`](src/asaguard/) | 联邦训练、攻击与防御实现，ASAGuard 的探针和投影位于 `method/` |
| [`configs/`](configs/) | 默认、调试与实验配置 |
| [`scripts/`](scripts/) | 实验命令生成、指标汇总与分析 |
| [`docs/`](docs/) | 方法说明、实验设置与结果索引 |
| [`results/cifar10/`](results/cifar10/) | CIFAR-10 逐轮原始指标 |

## Installation & Usage

在仓库根目录使用 Python 3.9 或更新版本安装。默认配置采用 FedAvg，攻击设置为 `none`。

```bash
python -m pip install -e .
python -m asaguard.fl.run --debug --print-config
python -m asaguard.fl.run --config configs/experiments/cifar10_dba.yaml --defense asaguard --print-config
```

配置以 [`configs/default.yaml`](configs/default.yaml) 为基础，由 `--config` 指定的 YAML 覆盖。仅指定 `--debug` 时叠加 [`configs/debug.yaml`](configs/debug.yaml)。命令行参数优先于 YAML。正式实验使用 GPU，并将本地数据放在 `dataset.data_dir` 指定的位置（默认 `data/`）。正式配置关闭自动下载，目录要求见[实验设置](docs/experiment_plan.md#data-preparation)。

以下命令依次预览单组实验、执行该组实验并汇总生成的指标。

```bash
python scripts/run_main_experiments.py --dataset cifar10 --attack dba --defense asaguard --dry-run
python scripts/run_main_experiments.py --dataset cifar10 --attack dba --defense asaguard --run
python scripts/collect_results.py --results-dir outputs --output outputs/summary.csv
```

新实验逐轮写入 `outputs/<dataset>/<attack>/<defense>/seed_<seed>/metrics.jsonl`。汇总脚本生成逐次运行的 `summary.csv` 和按数据集、攻击与防御分组的 `summary_avg.csv`。

## Experiments

[实验配置](configs/experiments/)覆盖 CIFAR-10、CIFAR-100 和 Tiny-ImageNet，包含 Model Replacement、DBA、Neurotoxin、A3FL 四种攻击设置，以及 FedAvg、Multi-Krum、Trimmed Mean、FLAME、FLIP、FDCR 和 ASAGuard 七种聚合或防御设置。[实验设置](docs/experiment_plan.md)给出模型、训练轮次与评估口径。

[现有结果](docs/results.md)包含 CIFAR-10 单种子下的 28 组逐轮指标。其中 24 组基线记录覆盖 200 轮。ASAGuard 在 Model Replacement、DBA、Neurotoxin 和 A3FL 下分别记录了前 44、37、25 和 27 轮，仅用于对应轮次的分析。
