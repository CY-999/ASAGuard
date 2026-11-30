# ASAGuard Method

## Counterfactual Probe Bank

服务器从干净训练集预留的参考样本中抽取输入 $x$，按配置选择触发器族 $f$，构造配对输入 $(x,T_f(x))$ 并采样目标类别 $y$。默认探针族包括局部贴片、低透明度混合、正弦扰动和几何形变。成对输入共用目标类别，以刻画触发变换对该目标类别的相对影响。

## Backdoor-Sensitive Subspace Estimator

设 $z_c(x;w)$ 为模型对类别 $c$ 的 logit。目标类别间隔 $M_y$ 是目标 logit 与最大的非目标 logit 之差。在第 $t$ 轮，服务器用当前全局模型 $w_t$ 计算每对探针的间隔梯度差。

$$
M_y(x;w) = z_y(x;w) - \max_{c\ne y} z_c(x;w),
\qquad
q_{x,f,y} = \nabla_w M_y(T_f(x);w_t) - \nabla_w M_y(x;w_t).
$$

梯度差描述触发输入相对于对应干净输入的目标间隔对参数变化的一阶敏感性。实现将范数超过数值阈值的梯度差按列堆叠，通过 SVD 提取正交基，SVD 失败时使用 QR 分解。`asaguard.subspace_rank` 为基向量数量上限。估计出的方向取决于参考样本、探针族、采样的目标类别和当前模型。

## Association-Safe Projection Aggregator

服务器从客户端更新中减去其在 $U_t$ 上的投影，并对投影后的更新等权聚合。

$$
\Delta_i^\perp = \Delta_i - U_t(U_t^\top \Delta_i),
\qquad
w_{t+1} = w_t + \frac{1}{|S_t|}\sum_{i\in S_t}\Delta_i^\perp.
$$

其中 $S_t$ 表示该轮参与客户端集合。[探针构造](../src/asaguard/method/probe_bank.py)与[子空间估计和投影](../src/asaguard/method/aggregation.py)由[服务器聚合流程](../src/asaguard/fl/server.py)调用。

## Projection Metrics

关联系数 $\|U_t^\top\Delta\|_2/(\|\Delta\|_2+\varepsilon)$ 衡量更新在敏感子空间中的相对幅度。每轮记录投影前后关联系数的客户端均值（`asaguard_ac_mean_before` 和 `asaguard_ac_mean_after`）、移除分量与原更新的范数比均值（`asaguard_projected_energy_ratio_mean`），以及子空间维数和梯度差向量数（`asaguard_subspace_rank` 和 `asaguard_num_q_vectors`）。
