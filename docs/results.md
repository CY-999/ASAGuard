# CIFAR-10 Results

## Recorded Runs

[原始指标](../results/cifar10/)包含 CIFAR-10、种子 123 的 28 组实验，每个 JSONL 文件逐轮记录一条数据，共 4,933 条。对应的[实验模板](../configs/experiments/)配置为 200 轮。FedAvg、Multi-Krum、Trimmed Mean、FLAME、FLIP 和 FDCR 在四种攻击设置下均记录了第 1–200 轮。

| Attack | ASAGuard Rounds | Metrics |
| --- | ---: | --- |
| Model Replacement | 1–44 | [JSONL](../results/cifar10/model_replacement/asaguard/seed_123/metrics.jsonl) |
| DBA | 1–37 | [JSONL](../results/cifar10/dba/asaguard/seed_123/metrics.jsonl) |
| Neurotoxin | 1–25 | [JSONL](../results/cifar10/neurotoxin/asaguard/seed_123/metrics.jsonl) |
| A3FL | 1–27 | [JSONL](../results/cifar10/a3fl/asaguard/seed_123/metrics.jsonl) |

ASAGuard 的记录覆盖各实验的早期轮次。跨方法分析应对齐同一攻击下共同记录的轮次。第 200 轮的比较仅适用于记录到该轮的方法。

## Result Processing

用下列命令汇总现有指标。汇总脚本提取每组记录的末轮指标。跨方法比较时应先核对轮次范围。绘图脚本另需 Matplotlib。

```bash
python scripts/collect_results.py --results-dir results/cifar10 --output outputs/cifar10_summary.csv
python -m pip install matplotlib
python scripts/analyze_results.py --results-dir results/cifar10 --analysis-dir outputs/analysis --dataset cifar10
```
