# ASAGuard Development Guidelines

## Method Scope

ASAGuard 是服务端联邦后门防御方法。以反事实探针对的目标类别间隔梯度差估计敏感子空间，将每个客户端更新投影至其正交补，再等权聚合。方法定义见 [ASAGuard Method](docs/ASAGuard.md)。

ASAGuard 禁止引入客户端净化或样本过滤、客户端风险评分、多信号加权、准入控制、更新降权或拒绝，以及 TEE、ZKP、区块链和 LLM 模块。

## Engineering Rules

- 保持模块化和配置驱动，通过配置设置数据路径。默认采用 FedAvg 且关闭攻击。
- 为主要功能提供调试模式冒烟检查，使用确定性种子，以 JSONL 或 CSV 记录指标。
- 将新实验输出写入 `outputs/`。保留 `results/` 中已跟踪的原始指标，禁止提交数据集、模型权重、检查点及运行日志。
- 完整实验须有明确请求。
