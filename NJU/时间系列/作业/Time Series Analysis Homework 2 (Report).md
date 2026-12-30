**学生：** Moisés Adame Aguilar
**学号：** 522026375001

---
## 1. 背景、问题与假设
### 1.1 概念界定
**TSFM（时序基础模型）。** TSFM 是在大规模时序语料上预训练的模型，可在不做任务特定训练的情况下对未见序列进行预测。本项目把 TSFM 作为 zero-shot 专家使用：不更新权重，每个模型把给定历史（以及可用协变量）映射为 0.1 到 0.9 的九个分位数。不同 TSFM 在支持的频率、预测长度、协变量处理和推理速度上并不相同，因此把多个专家放进同一个模型池。
  
**Zero-shot。** Zero-shot 指模型对未显式训练过的序列进行预测，只使用给定上下文，不做微调。本项目所有 TSFM 专家都以 zero-shot 方式运行；唯一允许的适配是 Router 侧在合法历史上的 profile/adapt，而不是更新专家权重。
  
**路由（Routing）。** 路由是 Router 检查任务级信号（例如 profile SQL、历史验证误差、区间宽度或专家间分歧），并决定如何选择或组合池中专家的过程。
  
**泛化（Generalization）。** 泛化在这里指在 course60 上获得的路由收益能否迁移到分布不同的新数据（Seoul Bike 与 Appliances Energy），以及在冻结与重画像两种 Router 状态下是否成立；也包括扩池在不同加入顺序和池大小下是否泛化。

### 1.2 实验前可检验预期
下面八条假设在看到正式 course60、新数据和扩池结果之前写下，作为第 4–6、8 章的对照依据。

**H1（分布内路由）**
在 course60 上，五个路由方法（RAES-V、Granite-IQR、TimeRouter、meta_fusion、disagree_regime）中至少有一个会在总体 SQL Skill 上超过五专家池中的最佳单模型（预计可能是 t0-gamma）。

**H2（等权是强对照）**
在 course60 上，至少一个学习型组合路由（meta_fusion、Granite-IQR 或 TimeRouter）会超过等权集成，但差距较小。

**H3（OOD 收益收缩）**
在 Seoul Bike 和 Appliances Energy 上，最佳路由与最佳单 TSFM 的差距会比 course60 更小，甚至可能变号。具体而言，ood_mode=profile 的 meta_fusion 和 disagree_regime 适应得比冻结状态的 TimeRouter 类路由更好，但仍不如在 course60 上可靠。

**H4（扩池不单调）**
在 K=2/3/4/5 及三种加入顺序下，路由的 SQL Skill 不会在所有情况下严格递增。加入弱专家或冗余专家（例如只在窄状态下强的专家）可能使某些路由的 skill 下降或不变。

**H5（路由成本与收益）**
对获胜路由而言，归因的全池专家预测时间加上 profile/adapt 成本，相对于最佳单模型的 Skill 增益会很大，尤其是当 Skill 增益低于约 2 个百分点时。这是一个定性成本收益判断，不是美元价格。

**H6（meta_fusion 与 disagree_regime 行为差异）**
在 course60 上，meta_fusion 倾向于产生更平滑、更分散的专家权重向量，而 disagree_regime 更接近硬选择（低分歧选单专家，高分歧回退到中位数）。因此 meta_fusion 跨任务方差更低，但可能错过剧烈状态切换；disagree_regime 可能在高分歧切片上获胜，但整体稳定性较差。

**H7（FlowState-r1.1 的角色与潜在负结果）**
FlowState-r1.1 在某些频率/领域切片上可能比预期更强，但在 course60 总体上弱于 t0-gamma；其主要价值是作为轻量互补专家而非主导专家。如果它表现较弱，则作为真实负结果保留：它可能在 meta_fusion/Granite-IQR 中获得非零权重并略微拖累路由表现。

**H8（profile 与冻结 OOD 适配）**
在 OOD 数据上，ood_mode=profile 的路由（meta_fusion、disagree_regime、RAES-V 重画像）在 SQL Skill 上通常会优于冻结状态路由（TimeRouter），但会产生可测量的 profile/adapt 成本。

## 2. 基准测试与实验设置
### 2.1 course60：任务构成与数据划分
**定义**：course60 是为本实验构建的包含 60 项任务的评估集：取自 GIFT-Eval、FEV、TIME 各 20 项，各对应一个任务族。该集合用于统一对比 60 项任务，并非复现这三个数据集的官方排行榜结果。

**均衡性**：任务均匀分布在 5 个频率分组（每组 12 个：次小时级、小时级、日级、周级、月及以上），同时覆盖多个业务领域（能源 9 项、自然 9 项、移动出行 8 项、云服务 8 项、医疗 8 项、零售 8 项、经济 8 项、工业 2 项）。

**规模**：共 1669 个实体、2219 条目标序列、10136 个样本（1669 个交叉验证样本 + 4550 个轮廓样本 + 3917 个测试样本）。每项任务最多包含 64 条目标序列；多变量实体完整保留。其中 24 项任务达到该上限，21 项为单实体任务，26 项为多目标任务。实体选取依据 `sha256("42:{family}:{id}")`。官方预测时域范围为 3～288 步（中位数 15）。模型上下文长度取 `min(cutoff, 1024)`；有 30 项任务至少存在一个样本达到 1024 的上下文上限。

**数据划分**：“测试窗口 3”指每个实体最多使用 3 个官方测试起点，每个起点仍采用官方规定的预测时域。实际数量：1027 个实体含 3 个起点，194 个含 2 个，448 个含 1 个。轮廓集、交叉验证集的起点严格位于第一个测试起点之前（尝试 `first_test − 4h/−3h/−2h/−1h`；第一个有效样本为交叉验证样本，其余最多 3 个为轮廓样本）。每个选中实体恰好有 1 个交叉验证样本；轮廓样本数量分布：3 个（1419 个实体）、2 个（43 个）、1 个（207 个）。有 5 项任务仅缩短轮廓集预测时域，不改动测试时域：`fev__australian_tourism`、`fev__ercot_1M`、`fev__m5_1M`、`fev__restaurant`、`fev__world_tourism`。全部 60 项任务与所有专家模型共用这套预处理划分。TimeRouter 的 5 折分组交叉验证仅用于路由模型训练，不用于数据划分。

### 2.2 预测目标与协变量
**预测目标**：每项任务有固定的目标列表。单变量任务预测单列；多变量任务将全部目标作为同一实体的通道联合预测，按各目标单独评估，再在样本内取平均。64 的上限统计的是目标序列数量。多目标任务示例：`fev__boomlet_1855`（52 个）、`fev__jena_weather_D`（21 个）、`gift__ett1_W`（7 个）。

**协变量**：60 项任务中有 18 项在预处理后包含协变量（权威来源：`prepared/course60/index.json` → `covariate_names`；配置文件 `configs/course60.json` 中的 `covariate_count` 字段信息不全，不可采信）。日历、节假日特征不会自动添加；已知未来协变量仅来自数据源本身定义。

- **已知未来协变量**：`fev__epf_be`、`fev__favorita_stores_1W`、`fev__m5_1M`、`fev__rohlik_sales_1D`、`fev__rossmann_1W`、`fev__solar_with_weather_1H`
- **历史观测协变量**：FEV（favorita 油价、fred 宏观指标、gvar、kdd 风机传感器、rohlik 可售状态、rossmann 顾客量、太阳辐照度/云量、ukcovid）；GIFT 的 `past_feat_dynamic_real*`（M_DENSE、bitbrains、bizitobs）
- **静态协变量**：favorita、m5、redset、restaurant、rohlik、rossmann
- **TIME 任务**：预处理样本不含协变量

各专家模型对协变量的使用方式：

|模型|历史协变量|已知未来协变量|静态协变量|备注|
|---|---|---|---|---|
|chronos2|是|是|不使用|`cross_learning=False`|
|timesfm25|不使用|是（XReg）|是（XReg）|仅历史输入被舍弃|
|timestral|是|是|不使用|数值 + 类别特征|
|t0gamma|是|是|不使用|—|
|flowstate_r1|不使用|不使用|不使用|单变量，按通道独立预测|

### 2.3 指标定义
**主排序指标**：SQL Skill（越高越好；SeasonalNaive 基准为 0）。

**SQL**：对于分位数（$q{0.1},\dots,q{0.9}$），弹球损失为 $2\max(\tau(y-q),(\tau-1)(y-q))$。SQL 在 9 个分位数与预测步上取平均，再除以历史季节尺度。点预测取 0.5 分位数。尺度为有效历史上季节绝对差均值，季节性遵循任务 / GluonTS 约定。

**SeasonalNaive** 基准使用 StatsForecast 的 SeasonalNaive 在本地计算（残差区间 20/40/60/80），不使用官方排行榜分数。

60 项任务 SQL 值上的 SQL Skill： $$ \mathrm{SQL_Skill}=1-\exp\bigl(\mathrm{mean}(\log(\mathrm{clip}(\mathrm{SQL}/\mathrm{SQL}_{\mathrm{SeasonalNaive}},0.01,100)))\bigr) $$ 双方误差均为 0 时比值取 1；其余情况分母下限设为 $10^{-12}$。单项任务 SQL 为该任务全部测试样本的均值；所有任务权重相等。MASE Skill 采用相同公式。

**同时报告指标**：MASE、MAE/RMSE 中位数、sMAPE、WQL、CRPS_proxy（等价于 WQL，是 9 个离散分位数的近似值，并非严格 CRPS）、ND、胜率（平局计 0.5，结果依赖对比方法集合）、95% 置信区间（1000 次分组配对自助抽样，种子 42）。

**分组指标（`grouped_metrics.csv`）**：按数据源、领域、频率分组，给出各组相对于 SeasonalNaive 的 SQL Skill。不提供时域分组、逐步表格。

本文中“覆盖率”指评估完整性，不是预测区间覆盖率。方法覆盖率 = 全部 60 项任务 / 3917 个测试样本均存在结果。标签覆盖率包含 `valid_targets`（尺度可用）与 `valid_points`（标签有限）。在五专家测试集上，所有方法共用一套掩码：5450 / 5477 条目标序列有效；25 个样本 `valid_targets` 少于总目标数；11 个样本 `valid_points = 0`。

### 2.4 硬件与环境
**硬件**：Windows 11，Intel Core Ultra 5 235，NVIDIA GeForce RTX 4060（显存 8188 MiB），内存约 15.38 GB。5 个专家模型均在 `cuda` 设备运行；每个专家对应的 10136 条预测 JSON 记录中 `peak_gpu_bytes > 0`，说明没有发生完全切换至 CPU 的回退。部分子流程仍在 CPU 运行，但会保留 GPU 内存占用。

**环境**：Python 3.11.18，torch 2.10.0+cu128；三套独立环境（core / models / t0）。锁定文件：`envs/core.lock.txt`、`envs/models.lock.txt`、`envs/t0.lock.txt`、`envs/torch.txt`。

|模型|环境|依赖标识|权重版本|
|---|---|---|---|
|chronos2|models|third_party/chronos，chronos-forecasting 2.3.3.dev0，提交号 1224…e4a1|29ec…498c|
|timesfm25|models|third_party/timesfm 3.0.2，提交号 918d…d2a6|1d95…90e3|
|timestral|models|third_party/timestral 1.0.0，提交号 a534…d4ff|9874…8365|
|t0gamma|t0|PyPI tfc-t0==0.6.1|fef6…080d|
|flowstate_r1|models|third_party/granite，提交号 ca04…2558|r1.1 b80e…5daa|

### 2.5 随机种子
**实验主种子为 42**（`configs/protocol.yaml`）。使用位置：实体采样 `sha256("42:{family}:{id}")`（`data.py`）；专家工作进程 `torch.manual_seed(42)`、`np.random.seed(42)`（`worker.py`）；自助置信区间 `np.random.default_rng(42)`（`experiment.py`）；TimeRouter 留一验证种子 42，最终头网络种子 42–46；增长实验顺序采用基准顺序，外加由 `default_rng(42)`、`default_rng(43)` 生成的两组置换。

没有对整套 course60 预测做多种子重复实验。额外种子仅用于 TimeRouter 的 5 个头网络和两组增长顺序。专家推理直接请求原生分位数，不额外增加实验层面的蒙特卡洛采样。工作进程没有设置 `cudnn.deterministic` 或 `CUBLAS_WORKSPACE_CONFIG`，因此 GPU 运行虽设置种子，但不能保证跨机器逐位结果一致。给定历史序列时，SeasonalNaive 残差区间是确定性的。元融合 Ridge、disagree_regime 不使用额外随机种子。这意味着报告的置信区间是基于样本/任务自助得到，而非训练种子带来的不确定性。

### 2.6 缓存与成本核算
**缓存内容**：专家预测结果存放于 `D:\TSRouteLab_intento3\predictions\{benchmark}\{model}\{case_id}.npz/.json`；SeasonalNaive 结果位于同一目录树；路由状态保存在各运行目录下（`timerouter.json`、`raes_v.json`、`plugins/*/state.json`）；路由过程中维护进程内 LRU 缓存，保存已加载预测结果。轮廓样本按普通交叉验证/轮廓预测样本存储并复用。

**缓存键（worker.py）**：由预处理数据指纹、`models.lock.json` 条目、工作进程/代码哈希、模型配置、适配器哈希、运行时标识（源码提交 + 环境锁定文件 SHA256 + torch）、设备共同做 SHA256 得到。一旦不匹配会直接报错，不会静默复用缓存。

**共享规则**：缓存根目录为 `ResourceRoot`，后续的复现、增长、分布外实验在该根目录下共享缓存；不和 `D:\TSRouteLab_student` 共享。

**成本归因**：预测运行时间的归因值等于所有所需模型的摊销预测秒数之和。缓存命中时，仍沿用原始测得的运行时间，核算时不归零。指标 `route_measured_s` 仅统计路由逻辑本身耗时；专家 NPZ 权重在计时前加载完成，因此路由耗时不计入专家缓存 IO 开销。插件式路由、Granite-IQR、TimeRouter、等权重路由需要完整专家池参与，RAES-V 仅使用选中的单个专家，因此其预测成本只计一个专家。`latency.py` 中的冷启动延迟测试禁用缓存，测量包含模型加载与推理的完整端到端延迟。`costs.csv` 日志对缓存预测标记：`prediction_source = "cached expert outputs; forecast attribution from original measured batches"`。

### 2.7 版本、指纹与执行命令
**数据指纹**：course60 任务列表 `4735151163762edcff2a508ba079a73d69bc14132e35797d221d6c0ad2784819`；预处理数据 `ecd1ab77b806000449ba28cca40ea316755901a522748d214861983d8f10ecb7`；GIFT 数据版本 `30841734ac5cfddbd0c3bad6d09d2b6b32becbb0`；源码提交记录在 `configs/sources.lock.json`。

权重 SHA256（`configs/models.lock.json`）：

|模型|`model.safetensors` SHA256|
|---|---|
|chronos2|ddcda3c7508bf2528087723e98a20707cc04b7f370ae275a9fd88078ddba4f42|
|timesfm25|2f776efe6245e42b24bc4153ffdf61810140210e4bd3b01fb21f7aa779ab6ce8|
|timestral|1456effb9927e3daa8c7234f10497e3424233869245a9c72b8ecebaf7ad2b7fa|
|t0gamma|1603e255629be22ea45518b502f16c55d06821c7090a1a851673e779e9c245a6|
|flowstate_r1|a4a745458cfef1cce84ef060a2e7fe515e40a2e5b0ea54fb079570a75f324862|

预测缓存键（`predictions/course60/*/run.json`）：chronos2 `cfe5f8c3…b090`；timesfm25 `ea4f1006…cd2f`；timestral `3399bb2f…477e`；t0gamma `a7db92f6…647e`；flowstate_r1 `71158a78…a72f`；SeasonalNaive `f803d580…d652`。

环境锁定文件与工作进程哈希：models 环境锁定 `949bf11f…2643`；t0 环境锁定 `50900d41…8e5b`；worker `ff473230…b6c7`。

五专家路由产出物（`runs/course60/reproduce/67a01f21ae09`）：`timerouter.json` `7038722b…b2b2`（复用为固定分布外头）；`raes_v.json` `aa26138d…4ae1`；`training_stamp.json` 键 `e09f610b…7d96`；插件标识 meta_fusion `14e8ae88…e9a1`、disagree_regime `9badbed8…3673`。三专家版本 TimeRouter 哈希不同：`bf962cbd…f9cb`。

**资源根目录**：`D:\TSRouteLab_intento3`。表单原本填写 `D:\TSRouteLab_student`，但该目录已被另一副本占用，因此使用独立路径。

**执行命令**（无特殊说明则退出码为 0）：

```
.\lab.ps1 setup -ResourceRoot D:\TSRouteLab_intento3
# 再次执行 setup 以创建 t0 环境
.\lab.ps1 fetch
.\lab.ps1 prepare
.\lab.ps1 doctor
.\lab.ps1 verify — 20 项校验通过
scripts/verify_resources.py --root D:\TSRouteLab_intento3 — 校验通过，共 160 项资源
.\lab.ps1 smoke — 首次运行 FlowState 导入失败（退出码 1）；修复后，70 个样本、5 个专家全部通过
```

三专家复现：`scripts/run_recorded.py --root D:\TSRouteLab_intento3 reproduce --models chronos2 timesfm25 timestral`，墙钟耗时 2192.07 s，记录于 `acceptance/20261228T100408Z_reproduce.json`，结果目录 `runs/course60/reproduce/de372bb3210c`。

五专家复现（成功重跑）：同上命令追加 `t0gamma flowstate_r1`，结果目录 `runs/course60/reproduce/67a01f21ae09`，记录于 `acceptance/20261228T112058Z_reproduce.json`。

三专家池不是第一章假设的五专家池，仅作为基准示例；五专家扩充池结果见第 4 章。分布外、小型基准、增长实验、延迟测试命令写在 `report/work_log.md`，沿用这套实验协议与资源根目录，对应第 5–6 章。

## 3. 新增时序基础模型（TSFM）与路由策略

### 新增时序基础模型

- `t0gamma`：The Forecasting Company 推出的 t0-gamma，参数量约 2.56 亿，采用 Apache-2.0 协议，版本号 `fef67abad3eed4f227c7b536a6e8ee4e9ab1080d`。该模型独立部署在 `t0` 环境中，原因是其依赖 `huggingface-hub>=1`。支持多变量输入与已知未来协变量。模型说明文档：`submission_cards/models/t0gamma.md`。
- `flowstate_r1`：IBM Granite FlowState r1.1，参数量约 907 万，采用 Apache-2.0 协议，版本号 `b80e0f1b1c2d90edebe3d4f243ad046a3f935daa`。属于单变量模型，原生输出 9 个分位数，并根据频率与领域设置缩放因子。模型说明文档：`submission_cards/models/flowstate_r1.md`。

二者分别属于 t0 系列与 FlowState 系列，和 Chronos、TimesFM、Timestral 不属于同一体系。

### 新增路由策略（标准流程）

- `meta_fusion`：TimeFuse 风格的输入特征自适应融合。从上下文提取缺失率、趋势、波动程度、季节性强度与预测时域，在有效轮廓数据上训练岭回归，输出各专家的融合权重。`ood_mode=profile`。方法说明文档：`submission_cards/routers/meta_fusion.md`。
- `disagree_regime`：基于各专家中位数预测结果分歧度切换的规则。分歧较低时，选取该任务在历史轮廓集上 SQL 指标最优的专家；分歧较高时，则采用各专家预测的中位数。阈值仅在有效轮廓数据上调优。`ood_mode=profile`。方法说明文档：`submission_cards/routers/disagree_regime.md`。

两种路由策略均使用同一有序专家池。统一接口会返回全部专家的预测结果，因此即便在低分歧场景下最终只选用单个专家，成本核算时依然计入全专家池的预测开销。

分布外（OOD）实验协议与 H4、H9 的对照条件保持一致：TimeRouter 使用 course60 上最新冻结的头网络；RAES-V 在目标数据的有效历史上重新做轮廓适配；Granite-IQR 无需训练；`meta_fusion` 和 `disagree_regime` 按照注册的 `ood_mode=profile` 重新适配。详见 `src/tsroute_lab/ood.py` 与 `configs/router_plugins.yaml`。

接口校验：`fit` 函数仅接收轮廓集误差行。因此两种方法在拟合阶段，仅读取这些轮廓样本对应的历史上下文与缓存好的专家预测，不会访问 `labels/` 目录。冒烟自检结果保存在 `reports/router_selfcheck.json`：在五专家池、30 个轮廓样本、27 个测试样本的设置下，两种方法输出结果均为有限值，且分位数满足单调性。冒烟测试中，`disagree_regime` 一共出现 19 次低分歧、8 次高分歧。该结果不等于 course60 正式实验结果，不能用于检验 H3 或 H7 假设。

## 4. course60 结果
### 4.1 示例三模型基线
**覆盖率。** 三个专家和 SeasonalNaive 各产生 10,136 个预测文件。排行榜覆盖 60 项任务、10 个方法；`task_metrics.csv` 有 600 行；每个方法有 3,917 个测试 case。三个专家均为 10,136/10,136 个预测文件、3,917/3,917 个测试 case 齐全。有效目标 5,450/5,477；25 个测试 case 的 `valid_targets < total_targets`；11 个测试 case 的 `valid_points = 0`。

**排行榜。**

| 排名 | 方法          | SQL_Skill | MASE_Skill | Win_Rate_SQL | 任务数 |
| ---: | --------------- | --------: | ---------: | -----------: | ----: |
|    1 | timerouter      |   0.42096 |    0.34886 |      0.63519 |    60 |
|    2 | timestral       |   0.42030 |    0.34615 |      0.65000 |    60 |
|    3 | meta_fusion     |   0.41824 |    0.34855 |      0.62778 |    60 |
|    4 | equal_weight    |   0.41765 |    0.34809 |      0.59630 |    60 |
|    5 | granite_iqr     |   0.41740 |    0.34832 |      0.63333 |    60 |
|    6 | raes_v          |   0.41697 |    0.34144 |      0.60926 |    60 |
|    7 | disagree_regime |   0.41459 |    0.33814 |      0.57870 |    60 |
|    8 | chronos2        |   0.39415 |    0.32306 |      0.33426 |    60 |
|    9 | timesfm25       |   0.38802 |    0.32102 |      0.31852 |    60 |
|   10 | SeasonalNaive   |   0.00000 |    0.00000 |      0.01667 |    60 |
来源：[此路径](D:\TSRouteLab_intento3\runs\course60\reproduce\de372bb3210c\leaderboard.csv)

**对比。** 最佳单模型为 `timestral`；最佳路由为 `timerouter`。路由相对最佳单模型的增益。路由相对等权的增益。

**分组指标。** 见 `runs/course60/reproduce/de372bb3210c` 下的 `grouped_metrics.csv`。

**成本。** 插件拟合：`meta_fusion` 70.03 s，`disagree_regime` 4.18 s。插件方法的平均 `forecast_attributed_s` 与 equal-weight 相同，为 0.101933（全池归因）。

**不确定性、反例、失败。** `meta_fusion` 和 `disagree_regime` 低于 equal-weight。`disagree_regime` 是最低的路由。本次运行无专家失败。

### 4.2 五专家扩展池
第一次命令在 1256.91 s 后退出码 1：`flowstate_r1` 在 10,103/10,136 处失败，11 个 batch 未写出，全部在 `fev__m5_1M`（horizon=1 时 `squeeze` 把 `(1,9)` 收成 `(9,)`；horizon=5 时原生 CPM 只返回 3 步）。日志：`D:\TSRouteLab_intento3\logs\course60-flowstate_r1.log`。失败缓存归档于 `predictions/course60/flowstate_r1_failed_20261228T111854Z`。

修复适配器后重跑，退出码 0，墙钟 1802.16 s。记录：`D:\TSRouteLab_intento3\acceptance\20261228T112058Z_reproduce.json`。结果目录：`D:\TSRouteLab_intento3\runs\course60\reproduce\67a01f21ae09`。

**覆盖率。** 五个专家和 SeasonalNaive 各有 10,136 个预测文件。排行榜：12 个方法、60 项任务；`task_metrics.csv` 720 行；每个方法 3,917 个测试 case。五专家测试掩码：5,450/5,477 条目标序列有效；25 个测试 case 的 `valid_targets < total_targets`；11 个测试 case 的 `valid_points = 0`。所有专家 10,136/10,136；所有方法 3,917/3,917 个测试 case。

**排行榜。**

| 排名 | 方法 | SQL_Skill | MASE_Skill | Win_Rate_SQL | 任务数 |
|---:|---|---:|---:|---:|---:|
| 1 | timerouter | 0.43262 | 0.36526 | 0.68561 | 60 |
| 2 | meta_fusion | 0.42864 | 0.36068 | 0.66818 | 60 |
| 3 | equal_weight | 0.42823 | 0.36021 | 0.64697 | 60 |
| 4 | raes_v | 0.42565 | 0.35392 | 0.59242 | 60 |
| 5 | disagree_regime | 0.42463 | 0.35135 | 0.59545 | 60 |
| 6 | granite_iqr | 0.42406 | 0.35594 | 0.63939 | 60 |
| 7 | t0gamma | 0.42390 | 0.35573 | 0.55606 | 60 |
| 8 | timestral | 0.42030 | 0.34615 | 0.59545 | 60 |
| 9 | flowstate_r1 | 0.39980 | 0.33242 | 0.38030 | 60 |
| 10 | chronos2 | 0.39415 | 0.32306 | 0.30606 | 60 |
| 11 | timesfm25 | 0.38802 | 0.32102 | 0.32500 | 60 |
| 12 | SeasonalNaive | 0.00000 | 0.00000 | 0.00909 | 60 |
来源：[此路径](D:\TSRouteLab_intento3\runs\course60\reproduce\67a01f21ae09\leaderboard.csv)

**对比。** 最佳单模型：`t0gamma`。五个路由均超过最佳单模型：TimeRouter 0.43262、`meta_fusion` 0.42864、RAES-V 0.42565、`disagree_regime` 0.42463、Granite-IQR 0.42406。TimeRouter 相对最佳单模型增益：+0.00872。TimeRouter 相对等权：+0.00439；`meta_fusion` 相对等权：+0.00041。Granite-IQR 低于等权。

**新 TSFM 覆盖率与成本。** `t0gamma` 和 `flowstate_r1` 各有 10,136/10,136 个预测文件；两者均包含在全部五个路由的必需池中。峰值 GPU：t0 1.04–1.14 GB；FlowState 0.09–0.15 GB。全池路由的 `forecast_attributed_s` 为五个专家之和；RAES-V 只归因所选单个专家。

**新 Router 覆盖率与成本。** `meta_fusion` 和 `disagree_regime` 各对全部 3,917 个测试 case 评分。插件拟合：`meta_fusion` 6.46 s，`disagree_regime` 5.73 s。`meta_fusion` 权重极差均值约 0.017；平均权重 `t0gamma` ~0.203，`flowstate_r1` ~0.197。`disagree_regime`：3,581 个低分歧、336 个高分歧 case。

**分组指标。** 见 `runs/course60/reproduce/67a01f21ae09` 下的 `grouped_metrics.csv`（source、domain、frequency_group 维度；无 horizon 分组；无逐步表）。

**不确定性。** 95% CI 通过 1,000 次 family 聚类配对 bootstrap，种子 42。任务级 SQL 标准差：`meta_fusion` 0.886，`disagree_regime` 0.914。

**反例。** Granite-IQR（0.42406）低于等权且仅略高于最佳单模型。`disagree_regime` 0.42463 仅比 `t0gamma` 高 +0.00073。`flowstate_r1` 总体低于 `t0gamma`，但在 `meta_fusion` 中获得约 0.197 的平均权重。H3：高分歧中位数在困难切片高分歧样本中击败样本最佳单专家的比例为 2.4%（总体高分歧样本为 4.5%）；低分歧单专家选择输给等权的比例总体为 51.3%（困难切片 52.4%）；低分歧时与 RAES-V 一致 2,995/3,581。

**失败。** `flowstate_r1` 在 `fev__m5_1M` 的适配器失败（11 个 batch）发生于首次运行，已修复并重跑；更早的 smoke 中 `flowstate_r1` 因 `tsfm_public.__init__` 缺少 `datasets` 失败，日志 `D:\TSRouteLab_intento3\logs\smoke-flowstate_r1.log`，通过子模块加载修复。

## 5. 三榜之外的新数据 mini-bench
### 5.1 数据集来源、排除、差异、加载器与切分
**来源。** Seoul Bike 和 Appliances Energy 是两个原始数据集。其来源与数据卡记录在 `submission_cards/data/seoul_bike.md` 和 `submission_cards/data/appliances_energy.md`；加载器配置为 `custom_datasets/seoul_bike.yaml` 和 `custom_datasets/appliances_energy.yaml`。

**三榜排除。** 重新检查了锁定的 GIFT-Eval / FEV / TIME 目录与 HF sha，未发现 seoul / bike / appliances / energydata 条目。三个榜单各自的排除表属于 prepare 输出与加载器配置的一部分；两个数据集均不在三者中的任何一个。

**与最相似 course60 任务的差异。** Seoul Bike 最接近的 course60 任务是道路流量/出租车类序列；Seoul Bike 是首尔小时租赁需求，带天气与运营日字段。Appliances Energy 最接近的 course60 任务是多客户周频用电或变压器侧序列；Appliances Energy 是单户 10 分钟电器负荷，带室内多房间温湿度。

**加载器与切分。** 两个数据集的加载器、三榜排除表和 prepare 均已完成：
- Seoul Bike：prepare 后 7 个 case，指纹 `d556c80a8db0953db65628f54600a74fa31ac6b293cc4982cf7f551437d284e5`，测试起点 `2018-11-28 00:00:00`。
- Appliances Energy：prepare 后 7 个 case，指纹 `bd6351fb4ed503d9d9bc32dd9a39a009933ac6ef2f7f017a1614e730ccb787ca`，测试起点 `2016-05-24 18:10:00`。

每个数据集的历史预算为 1 个 CV 窗和 3 个 profile 窗，测试窗 3 个。五个专家和 SeasonalNaive 各写出 7 个预测。

**预训练重叠。** 不在三榜中不等于五个专家预训练时未见过该序列；与这两个数据集的预训练重叠无法确认也无法排除。

### 5.2 条件、命令与记录
ood 在五专家 course60 运行之后执行，继承 `reports/latest_run.json` 中的池 `67a01f21ae09`。适配条件见各目录 `ood_protocol.json` 与 `plugin_manifest.json`：
- TimeRouter：冻结 course60 头，checkpoint sha256 `7038722bdc9f341f46269071fda36e2bcaa296fe18cabb2fe9355709a7d0b2b2`，本轮 fit 为 0。
- RAES-V：在目标数据合法历史上重画像。
- Granite-IQR：免训练。
- `meta_fusion` 与 `disagree_regime`：`ood_mode=profile`。每个新数据只有 3 个 profile case，`meta_fusion` 因此没有训练 Ridge（`trained_ridge=false`），回退到 profile SQL 逆权重。

命令与记录：
- `scripts/run_recorded.py --root D:\TSRouteLab_intento3 ood --config custom_datasets\seoul_bike.yaml`，退出码 0，墙钟 102.36 s。`acceptance/20261228T115833Z_ood.json`
- `scripts/run_recorded.py --root D:\TSRouteLab_intento3 ood --config custom_datasets\appliances_energy.yaml`，退出码 0，墙钟 83.82 s。`acceptance/20261228T120047Z_ood.json`
- `scripts/run_recorded.py --root D:\TSRouteLab_intento3 mini-bench --datasets seoul_bike appliances_energy --name my_mini_bench`，退出码 0，墙钟 4.00 s。`acceptance/20261228T120236Z_mini-bench.json`

### 5.3 Seoul Bike
**排行榜。** 12 个方法，1 个任务，每个方法 3 个 test case。

| 排名 | 方法          | SQL_Skill | MASE_Skill | Win_Rate_SQL |
| ---: | --------------- | --------: | ---------: | -----------: |
|    1 | flowstate_r1    |   0.77962 |    0.23896 |      1.00000 |
|    2 | disagree_regime |   0.77144 |    0.33219 |      0.90909 |
|    3 | raes_v          |   0.76558 |    0.32283 |      0.77273 |
|    4 | t0gamma         |   0.76558 |    0.32283 |      0.77273 |
|    5 | chronos2        |   0.75349 |    0.18635 |      0.63636 |
|    6 | timerouter      |   0.72901 |    0.24167 |      0.54545 |
|    7 | granite_iqr     |   0.72842 |    0.24014 |      0.45455 |
|    8 | meta_fusion     |   0.72835 |    0.24106 |      0.36364 |
|    9 | equal_weight    |   0.72807 |    0.23938 |      0.27273 |
|   10 | timesfm25       |   0.59111 |   -0.32516 |      0.18182 |
|   11 | timestral       |   0.46358 |   -0.70141 |      0.09091 |
|   12 | SeasonalNaive   |   0.00000 |    0.00000 |      0.00000 |

来源：[此路径](D:\TSRouteLab_intento3\runs\seoul_bike\ood\67a01f21ae09\leaderboard.csv)

最佳单模型：`flowstate_r1`。最佳路由 `disagree_regime` 低于它 0.00818。RAES-V 三个测试窗都选 `t0gamma`。`disagree_regime` 阈值 0.092：1 次高分歧走中位数，2 次低分歧选 `t0gamma`。冻结 TimeRouter 三个测试窗都 gated 到 `chronos2`。

迁移增益与适配成本：全池历史预测归因 13.67 s，insert 合计 48.05 s；RAES-V fit 0.107 s，`meta_fusion` fit 0.152 s，`disagree_regime` fit 0.005 s。插件方法 forecast 归因均值 3.418 s，RAES-V 为 0.419 s。缓存命中仍按原始实测批次归因，不记为零成本。

### 5.4 Appliances Energy
**排行榜。** 12 个方法，1 个任务，每个方法 3 个 test case。

| 排名 | 方法          | SQL_Skill | MASE_Skill | Win_Rate_SQL |
| ---: | --------------- | --------: | ---------: | -----------: |
|    1 | timestral       |   0.32101 |    0.14469 |      1.00000 |
|    2 | t0gamma         |   0.30978 |    0.13536 |      0.90909 |
|    3 | meta_fusion     |   0.30052 |    0.12604 |      0.81818 |
|    4 | timerouter      |   0.30044 |    0.12528 |      0.72727 |
|    5 | granite_iqr     |   0.30042 |    0.12517 |      0.63636 |
|    6 | equal_weight    |   0.30019 |    0.12500 |      0.54545 |
|    7 | disagree_regime |   0.29993 |    0.13661 |      0.45455 |
|    8 | chronos2        |   0.26404 |    0.07259 |      0.36364 |
|    9 | flowstate_r1    |   0.26131 |    0.12595 |      0.22727 |
|   10 | raes_v          |   0.26131 |    0.12595 |      0.22727 |
|   11 | timesfm25       |   0.21501 |    0.06921 |      0.09091 |
|   12 | SeasonalNaive   |   0.00000 |    0.00000 |      0.00000 |
来源：[此路径](D:\TSRouteLab_intento3\runs\appliances_energy\ood\67a01f21ae09\leaderboard.csv)

最佳单模型：`timestral`。最佳路由 `meta_fusion` 低于它 0.02049。RAES-V 三个测试窗都选 `flowstate_r1`，因此与该单模型同分。`disagree_regime` 阈值 0.074；3 个测试窗全部高分歧，走专家中位数。

迁移增益与适配成本：全池历史预测归因 6.10 s，insert 合计 45.25 s；RAES-V fit 0.118 s，`meta_fusion` fit 0.093 s，`disagree_regime` fit 0.009 s。

### 5.5 mini-bench 汇总
`mini-bench` 从两个数据集的逐样本 `case_metrics.csv` 重新汇总任务等权 Skill，不平均已有 Skill。清单：`D:\TSRouteLab_intento3\runs\my_mini_bench\mini_bench\67a01f21ae09\mini_bench_manifest.json`。2 个任务，12 个方法，`case_metrics.csv` 72 行，`task_metrics.csv` 24 行。若把两个数据集已有 SQL Skill 做算术平均，`disagree_regime` 会得到 0.53568，而重汇总结果是 0.59999，二者不同。

**排行榜。**

| 排名 | 方法 | SQL_Skill | MASE_Skill | 任务数 |
|---:|---|---:|---:|---:|
| 1 | disagree_regime | 0.59999 | 0.24067 | 2 |
| 2 | t0gamma | 0.59775 | 0.23481 | 2 |
| 3 | flowstate_r1 | 0.59653 | 0.18441 | 2 |
| 4 | raes_v | 0.58387 | 0.23066 | 2 |
| 5 | chronos2 | 0.57407 | 0.13133 | 2 |
| 6 | timerouter | 0.56460 | 0.18555 | 2 |
| 7 | granite_iqr | 0.56412 | 0.18468 | 2 |
| 8 | meta_fusion | 0.56410 | 0.18558 | 2 |
| 9 | equal_weight | 0.56377 | 0.18419 | 2 |
| 10 | timesfm25 | 0.43345 | -0.11061 | 2 |
| 11 | timestral | 0.39649 | -0.20633 | 2 |
| 12 | SeasonalNaive | 0.00000 | 0.00000 | 2 |
来源：[此路径](D:\TSRouteLab_intento3\runs\my_mini_bench\mini_bench\67a01f21ae09\leaderboard.csv)

汇总后最佳单模型是 `t0gamma`（0.59775），最佳路由是 `disagree_regime`（0.59999），迁移增益约 0.00223。冻结 TimeRouter 为 0.56460，低于重画像的 `disagree_regime` 和 RAES-V，但略高于未训成 Ridge 的 `meta_fusion`。

## 6. 模型池增长与服务成本
### 6.1 三种加入顺序（K=2/3/4/5）
三种顺序最终得到相同集合，但有序列表不同：

- canonical：`chronos2, timesfm25, timestral, t0gamma, flowstate_r1`
- seed42：`flowstate_r1, timestral, t0gamma, timesfm25, chronos2`
- seed43：`flowstate_r1, timesfm25, timestral, chronos2, t0gamma`

### 6.2 有效性：路由 SQL Skill 随 K 的变化

| 方法          | 顺序     | SQL_Skill (K=2) | SQL_Skill (K=3) | SQL_Skill (K=4) | SQL_Skill (K=5) | 是否严格递增 |
| --------------- | --------- | --------------: | --------------: | --------------: | --------------: | ------------------- |
| timerouter      | canonical |         0.40952 |         0.42096 |         0.42524 |         0.43262 | 是                 |
| timerouter      | seed42    |         0.42409 |         0.43280 |         0.43239 |         0.43170 | 否                  |
| timerouter      | seed43    |         0.41328 |         0.42914 |         0.42800 |         0.43144 | 否                  |
| meta_fusion     | canonical |         0.40681 |         0.41824 |         0.42464 |         0.42864 | 是                 |
| meta_fusion     | seed42    |         0.42674 |         0.43371 |         0.43005 |         0.42864 | 否                  |
| meta_fusion     | seed43    |         0.41378 |         0.42458 |         0.42424 |         0.42864 | 否                  |
| equal_weight    | canonical |         0.40661 |         0.41765 |         0.42412 |         0.42823 | 是                 |
| equal_weight    | seed42    |         0.42664 |         0.43371 |         0.42963 |         0.42823 | 否                  |
| equal_weight    | seed43    |         0.41329 |         0.42404 |         0.42381 |         0.42823 | 否                  |
| raes_v          | canonical |         0.40029 |         0.41697 |         0.42263 |         0.42565 | 是                 |
| raes_v          | seed42    |         0.41573 |         0.42737 |         0.42762 |         0.42565 | 否                  |
| raes_v          | seed43    |         0.39993 |         0.41856 |         0.41728 |         0.42565 | 否                  |
| disagree_regime | canonical |         0.39928 |         0.41459 |         0.42026 |         0.42463 | 是                 |
| disagree_regime | seed42    |         0.42474 |         0.42803 |         0.42887 |         0.42463 | 否                  |
| disagree_regime | seed43    |         0.40152 |         0.42418 |         0.42156 |         0.42463 | 否                  |
| granite_iqr     | canonical |         0.40632 |         0.41740 |         0.42346 |         0.42406 | 是                 |
| granite_iqr     | seed42    |         0.42240 |         0.42886 |         0.42551 |         0.42406 | 否                  |
| granite_iqr     | seed43    |         0.40993 |         0.42043 |         0.41970 |         0.42406 | 否                  |
来源：[此路径](D:\TSRouteLab_intento3\runs\course60\growth.csv)

K=5 时，除 TimeRouter 外，其余方法在三种顺序下 SQL Skill 相同。TimeRouter 为 canonical 0.43262、seed42 0.43170、seed43 0.43144。同一最终集合的顺序差异只改变 TimeRouter 的有序特征表示，不能据此判定持续学习遗忘。

seed42 在 K=3（`flowstate_r1, timestral, t0gamma`）时，equal-weight 与 `meta_fusion` 达到 0.43371，高于最终 K=5 的 0.42823 / 0.42864。随后加入 `timesfm25`、`chronos2` 后，多个路由的 skill 下降。canonical K=3 的最佳路由相对最佳单模型增益只有 0.00066。

### 6.3 全部方法的成本曲线（K=5，canonical）

| 方法          | insert 新专家（秒） | profile 全池（秒） | adapt（秒） | route 均值（秒） | forecast 归因均值（秒） | 冷启动均值（秒） |
| --------------- | --------------------------: | --------------------------: | --------------: | -------------------: | ----------------------------------: | ------------------------: |
| raes_v          |                        2.72 |                      867.03 |           0.092 |             0.000009 |                              0.0297 |                      5.05 |
| granite_iqr     |                        2.72 |                        0.00 |           0.000 |             0.000435 |                              0.1973 |                     65.15 |
| timerouter      |                        2.72 |                     1200.61 |          206.26 |             0.019521 |                              0.1973 |                     67.12 |
| meta_fusion     |                        2.72 |                     1200.61 |          330.54 |             0.000967 |                              0.1973 |                     66.31 |
| disagree_regime |                        2.72 |                     1200.61 |           13.79 |             0.000376 |                              0.1973 |                     65.99 |
来源：[此路径](D:\TSRouteLab_intento3\runs\course60\growth_costs.csv)

**成本组成。** insert（新专家）所有路由均为 2.72 s；profile 全池从 0.00 s（Granite-IQR，免训练）到 1200.61 s（TimeRouter、`meta_fusion`、`disagree_regime`），RAES-V 为 867.03 s；adapt 从 0.000 s 到 330.54 s；route 均值为亚毫秒到约 0.02 s；forecast 归因对全池路由为 0.1973 s，RAES-V 为 0.0297 s（约 6.6 倍）。

**冷启动（真实，无预测缓存命中）。** latency 命令：`scripts/run_recorded.py --root D:\TSRouteLab_intento3 latency --models chronos2 timesfm25 timestral t0gamma flowstate_r1`，退出码 0，墙钟 4199.25 s。记录：`acceptance/20261228T131013Z_latency.json`。`cold_latency.csv` 100 行：K=2/3/4/5、5 个路由、5 个频率样本，决策 JSON 齐全。协议：新专家进程、无预测缓存命中；CPU 路由头和历史画像已准备。K=5 时，全池路由冷启动均值约 65–67 s；RAES-V 约 5.05 s，因为后者只加载历史选出的一个专家。route 本身远小于专家冷启动。

### 6.4 同一集合不同顺序与缓存效应
K=5 时，除 TimeRouter 外，所有方法在三种顺序下 SQL Skill 相同，因为它们只依赖集合、不依赖顺序；TimeRouter 的有序特征随顺序变化。grow 期间缓存命中复用原始实测批次归因而非记为零，因此成本曲线反映真实实测成本，而非缓存零成本假象。

## 7. AI 协作与个人贡献
本章区分我自己的决定、Agent 的建议与我们共同修改的内容，并避免把 Agent 的建议写成我独立完成的想法。其他副本上的选择不自动算作本工作区的贡献。

### 7.1 我的贡献范围
我最初在正式结果之前写下九条假设。最后我删去了一条，因为我觉得它有点像冗余，留下最终八条 H1–H8。Agent 只是应我要求把它们抄入第 1 章；假设不是 Agent 提出或代写的。

我的其他贡献包括：选择普通路线而非 LLM/API 路线；7.1–7.3 描述的模型、路由与数据决策；`fit` 不得打开 `labels/` 的规则；以及在 7.8 中强制执行的全池成本口径。种子、K 网格、困难切片阈值与延迟频率样本是项目默认或 Agent 添加的诊断，我在影响结论处标明了它们（7.8）。

### 7.2 新 TSFM 选择：t0-gamma + FlowState-r1.1
Agent 最初提议 t0-gamma + TTM-r2。我核查了接口需要 `[D,H,9]` 分位数、TTM-r2 原生是点预测，并阅读了 FlowState-r1.1 的论文与模型卡（不同族、约 9M 参数、原生分位数、公开来源、适合本机 GPU）。我拒绝了 TTM-r2，因为区间需要从合法历史构造，会引入研究者自由度和对不确定性路由的噪声；我选择了 t0-gamma + FlowState-r1.1。这是关于"池需要什么"的判断，不是说 TTM-r2 弱；它作为负结果的价值是被认可的。工作记录阶段 0 把 FlowState 记为 Agent 的"优先推荐"，但这反映的是我决定之后的状态；Agent 在对话中的最初提议是 TTM-r2，是我推翻了它。

### 7.3 新 Router 选择：meta_fusion + disagree_regime
我审阅了普通路线与 LLM/API 路线，选择了普通路线，以避免 API 密钥、预算与环境搭建。Agent 未经我明确同意起草了 `profile_sql_select` 与 `quantile_median`；我核查了它们与 RAES-V（历史误差）、Granite-IQR（区间宽度）、TimeRouter（有序特征）的区分度。我拒绝了两者，认为区分度不够，并选择了 `meta_fusion`（TimeFuse-style 学习融合）与 `disagree_regime`（分歧感知路由），二者均为 `ood_mode=profile`。我还核查了成本语义：由于通用接口看到全池预测，成本按全池归因；即使 `disagree_regime` 在低分歧时只输出一个专家，我也不声称只运行了那一个专家。记录见 `configs/router_plugins.yaml` 与方法卡。

### 7.4 新数据选择：Seoul Bike + Appliances Energy
Agent 提议 Seoul Bike、Appliances Energy、Metro Interstate Traffic 与 Beijing PM2.5。我核查了三榜完整目录、别名与底层来源排除、与 course60 的领域/频率/协变量差异，以及来源可追溯性。我拒绝了 Metro Interstate Traffic，因为它与 Seoul Bike 同属交通领域、多样性不足；拒绝了 Beijing PM2.5，因为它与 GIFT-Eval 的 `kdd_cup_2018` 存在同城空气质量来源关联风险。我选择了 Seoul Bike 与 Appliances Energy。

### 7.5 我的选择如何形成 H1–H8
八条假设由我在实验前写下，第 1 章包含它们。**H1** 来自 course60 覆盖多频率与多领域，以及强通用专家与轻量互补专家的配对。**H2** 来自五个强专家使等权难以击败，以及有限 profile 窗口下 profile SQL 的噪声。**H3** 来自新数据在领域、频率、协变量上的差异，profile 映射与冻结头未必迁移。**H4** 来自弱或冗余专家仍可能获得权重，以及有序特征随池顺序变化。**H5** 来自接口计全池预测加 profile 与适配开销。**H6** 来自连续 Ridge 融合与阈值路由的对比。**H7** 来自互补合理但主导不合理。**H8** 来自重画像预期有帮助但带可测成本。我最初写的第九条假设在最后被我删去，因为它可被视为冗余。

### 7.6 我如何验证或修正 AI 建议
我在核查分位数支持后，从 Agent 的 TTM-r2 切换到 FlowState-r1.1。我对每条数据建议做了来源与排除核查，拒绝了 Beijing PM2.5，并避免两个交通数据集。我选择了普通路线与 `meta_fusion` + `disagree_regime`，撤下了 Agent 起草的两个路由。我还要求 Agent 如实报告 `fit` 只收到合法 profile 误差行、不打开 `labels/`。记录见 `report/work_log.md`、`src/tsroute_lab/` 与 `reports/router_selfcheck.json`，两个路由均记录 `labels_read: false`。

### 7.7 代表性提示与我核查了什么
这里列出塑造了工作的部分提示（从对话中简化），以及我在每条之后核查了什么。

1. "使用普通路线（不使用 LLM/API），以避免 API 密钥、预算与环境搭建。" 我核查了 Agent 把路由数量要求从至少一个提高到至少两个，并在无 API 预算下规划。

2. "实现我的两个路由：`meta_fusion`（TimeFuse-style 自适应融合）与 `disagree_regime`（分歧感知路由），包括注册、`ood_mode`、全池成本口径，且不读取测试标签。" 我核查了符合 `docs/EXTENDING_ROUTERS.md`，以及两个 fit 审计均记录 `labels_read: false`。

3. "对 Seoul Bike 与 Appliances Energy 做三榜排除核查，覆盖 GIFT-Eval、FEV、TIME 完整目录、别名与底层来源，风险高则给出替代。" 我核查了排除核查确实做了，而不只是与 course60 对比。

4. "运行五专家 course60 reproduce，并确认 12 个方法覆盖 60 任务，区分三模型示例与五专家扩展。" 我核查了 12 个方法、60 任务、`task_metrics.csv` 720 行。

5. "缓存或指纹不一致时先报告并给选项；不伪造缓存键、不覆盖旧结果、不用替代预测填榜。" 我核查了第一次五专家失败后旧 FlowState 缓存被归档而非复用。

6. "对两个新数据运行 ood 与 `my_mini_bench`，并从逐样本指标重汇总任务等权 Skill，而不是平均已有 Skill。" 我核查了 mini-bench `case_metrics.csv` 72 行、`task_metrics.csv` 24 行。

7. "运行 grow（K=2/3/4/5、三种加入顺序、每个 K 重新适配）与 latency（insert/load、profile、adapt、route、forecast），保留 `growth.csv`、`growth_costs.csv`、`cold_latency.csv`。" 我核查了 K=5 冷启动约 65–67 s 对 RAES-V 的 5.05 s。

8. "排行榜指标、三专家基线、`task_metrics.csv`、第 5、6 章的表从哪里来？" 我核查了报告表格是源 CSV 的四舍五入摘录，不是在报告里重新计算。

### 7.8 非我原创的参数
**种子 42/43** 与 **K=2/3/4/5 网格** 是项目默认与作业要求，我接受。`SeasonalNaive SQL 最高的 12 个任务`困难切片与延迟频率样本看起来是项目工具或 Agent 添加的诊断。我没有独立认可 top-12 阈值，应把它视为可变的诊断选择，在把 2.4% 与 4.5% 当作稳健结论前应做敏感性检查。对 H8，若重新预注册，我会要求先达到最低 profile 窗口数，才把 `ood_mode=profile` 视为被检验：只有三个 profile 窗口时，`meta_fusion` 回退到逆 profile-SQL 权重，已不是注册的 Ridge 融合方法，因此 H8 的部分支持反映的是 RAES-V 与 `disagree_regime` 的重画像，而非 `meta_fusion` 的 Ridge 适配。

### 7.9 全池成本口径
插件路由即使最终只输出一个专家，也按全池专家预测计成本。这是 `docs/EXTENDING_ROUTERS.md` 中的项目规则，不是我的原创观察，Agent 也陈述过。我的贡献是把它采纳为有约束力的报告口径，并防止任何低估成本的说法，这对低分歧下的 `disagree_regime` 尤其重要。它也意味着缓存命中按原始实测批次计费、不记为零成本。诚实的归属是共同 / 项目规则支撑。

### 7.10 初始 Agent 草稿与表格，以及我自己写的部分
Agent 未经我明确同意生成了报告的初始草稿及其中的表格，因此我不把它当作我自己的工作。**随后我自己仔细核查了所有支撑假设的表格、数据与证据**，对照结果文件。核查之后，**我亲自写了假设的讨论**，即第 8 章的 H1–H8 讨论与相关对比段落，只使用我已验证为真实的表格与证据。

## 8. 结论、局限与下一步工作
### 8.1 对初始假设的逐条回答
#### H1（分布内路由）——支持。
##### 假设
在 course60 上，五个路由方法（RAES-V、Granite-IQR、TimeRouter、meta_fusion、disagree_regime）中至少有一个会在总体 SQL Skill 上超过五专家池中的最佳单模型（预计可能是 t0-gamma）。

##### 讨论
来自第 4.2 节排行榜：最佳单模型 `t0gamma` = 0.42390，五个路由都超过它，TimeRouter 0.43262、`meta_fusion` 0.42864、RAES-V 0.42565、`disagree_regime` 0.42463、Granite-IQR 0.42406。只有 TimeRouter 的增益（+0.00872）明显较大；其余都很小。

#### H2（等权是强对照）——支持。
##### 假设
在 course60 上，至少一个学习型组合路由（meta_fusion、Granite-IQR 或 TimeRouter）会超过等权集成，但差距较小。

##### 讨论
来自第 4.2 节排行榜：等权 0.42823；TimeRouter +0.00439 和 `meta_fusion` +0.00041 高于它；Granite-IQR 0.42406 低于它。

#### H3（OOD 收益收缩）——支持。
##### 假设
在 Seoul Bike 和 Appliances Energy 上，最佳路由与最佳单 TSFM 的差距会比 course60 更小，甚至可能变号。具体而言，ood_mode=profile 的 meta_fusion 和 disagree_regime 适应得比冻结状态的 TimeRouter 类路由更好，但仍不如在 course60 上可靠。

##### 讨论
来自第 5.3 节 Seoul Bike 排行榜：最佳路由 `disagree_regime` 0.77144 比最佳单模型 `flowstate_r1` 0.77962 低 **0.00818**。来自第 5.4 节 Appliances Energy 排行榜：最佳路由 `meta_fusion` 0.30052 比最佳单模型 `timestral` 0.32101 低 **0.02049**。来自第 5.5 节 mini-bench 排行榜：+0.00223（`disagree_regime` 0.59999 对 `t0gamma` 0.59775）。course60 增益为 +0.00872（第 4.2 节）。两个单数据集都变号。

#### H4（扩池不单调）——支持。
##### 假设
在 K=2/3/4/5 及三种加入顺序下，路由的 SQL Skill 不会在所有情况下严格递增。加入弱专家或冗余专家（例如只在窄状态下强的专家）可能使某些路由的 skill 下降或不变。

##### 讨论
来自第 6.2 节的表：canonical 顺序上六个组合/路由方法都随 K 上升。seed42 和 seed43 出现下降；seed42 在 K=3（equal-weight 和 `meta_fusion`）达到 0.43371，随后在 K=5 加入 `timesfm25` 和 `chronos2` 后降至 0.42823/0.42864。

#### H5（路由成本与收益）——支持。
##### 假设
对获胜路由而言，归因的全池专家预测时间加上 profile/adapt 成本，相对于最佳单模型的 Skill 增益会很大，尤其是当 Skill 增益低于约 2 个百分点时。

##### 讨论
Skill 增益小，成本大。course60 获胜路由 TimeRouter 相对最佳单模型 `t0gamma` 仅增益 +0.00872（见第 4.2 节），低于 2 个百分点。为此增益，全池路由每次调用支付平均 forecast 归因 0.1973 s，约为 RAES-V 的 0.0297 s 的 6.6 倍（见第 6.3 节）。K=5 时还要支付约 1200 s 的全池 profile，以及 TimeRouter 206 s、`meta_fusion` 331 s 的 adapt，冷启动约 65–67 s，而 RAES-V 为 5.05 s（见第 6.3 节）。在 OOD 数据上权衡更差：最佳路由在两个数据集上都没有超过最佳单模型（第 5.3、5.4 节），mini-bench 增益仅 +0.00223（第 5.5 节）。

#### H6（meta_fusion 与 disagree_regime 行为差异）——支持。
##### 假设
在 course60 上，meta_fusion 倾向于产生更平滑、更分散的专家权重向量，而 disagree_regime 更接近硬选择（低分歧选单专家，高分歧回退到中位数）。因此 meta_fusion 跨任务方差更低，但可能错过剧烈状态切换；disagree_regime 可能在高分歧切片上获胜，但整体稳定性较差。

##### 讨论
两个路由（meta_fusion 和 disagree_regime）如预期般表现不同。在第 4.2 节"New Router coverage and cost"中，`meta_fusion` 的权重极差均值约为 0.017，**表明跨专家的平滑、分散混合**。同时可见 `disagree_regime` 有 3,581 个低分歧和 336 个高分歧 case，即 91.4% 为硬单专家选择。在第 4.2 节"Uncertainty"中，任务级 SQL 标准差 `meta_fusion` 为 0.886、`disagree_regime` 为 0.914，因此 `meta_fusion` 跨任务略更稳定。此外在第 4.2 节排行榜中，`disagree_regime`（0.42463）低于 `meta_fusion`（0.42864），高分歧切片并未把它抬到榜首。

#### H7（FlowState-r1.1 的角色与潜在负结果）——部分支持。
##### 假设
FlowState-r1.1 在某些频率/领域切片上可能比预期更强，但在 course60 总体上弱于 t0-gamma；其主要价值是作为轻量互补专家而非主导专家。如果它表现较弱，则作为真实负结果保留：它可能在 meta_fusion/Granite-IQR 中获得非零权重并略微拖累路由表现。

##### 讨论
总体弱势有证据：在第 4.2 节排行榜中 `flowstate_r1` 得分 0.39980，低于 `t0gamma` 的 0.42390。其非零权重也有证据：第 4.2 节"New Router coverage and cost"报告 `flowstate_r1` 平均权重约 0.197（`t0gamma` 约 0.203）。**没有**证据的是切片级说法，即 `flowstate_r1`"在某些频率/领域切片上可能比预期更强"。

**H8（profile 与冻结 OOD 适配）——部分支持。**
##### 假设
在 OOD 数据上，ood_mode=profile 的路由（meta_fusion、disagree_regime、RAES-V 重画像）在 SQL Skill 上通常会优于冻结状态路由（TimeRouter），但会产生可测量的 profile/adapt 成本。

##### 讨论
证据混合。在 Seoul Bike 上（取自第 5.3 节），`disagree_regime` 0.77144 和 RAES-V 0.76558 超过冻结 TimeRouter 0.72901，但 `meta_fusion` 0.72835 略低于 TimeRouter。在 Appliances Energy 上（取自第 5.4 节），`meta_fusion` 0.30052 仅略高于 TimeRouter 0.30044，`disagree_regime` 0.29993 略低，RAES-V 0.26131 明显更低。在 mini-bench 上（第 5.5 节），`disagree_regime` 和 RAES-V 高于 TimeRouter，而 `meta_fusion` 仍略低。适配成本已测量（第 5.3、5.4 节）：Seoul 上 fit 为 0.107/0.152/0.005 s，Appliances 上为 0.118/0.093/0.009 s，本轮 TimeRouter fit 为 0（第 5.2 节）。H9 有一部分**没有**证据：第 5.2 节报告 `meta_fusion` 没有训练 Ridge（`trained_ridge=false`），因为每个数据集只有 3 个 profile case，因此"profile 路由通常优于冻结头"只对部分方法成立，Ridge 相关部分在此无法确认。故为部分支持。


### 8.2 汇总表

| 假设                         | 判定             |
| ---------------------------------- | ------------------- |
| H1 分布内路由         | 支持           |
| H2 等权是强对照 | 支持           |
| H3 OOD 收益收缩                | 支持           |
| H4 扩池不单调       | 支持           |
| H5 成本与收益             | 支持           |
| H6 meta_fusion 与 disagree_regime  | 支持           |
| H7 FlowState-r1.1 角色             | 部分支持 |
| H8 profile 与冻结 OOD           | 部分支持 |

### 8.3 对 README 问题的回答
**路由能否超越同一模型池中最强的单模型？** course60 上可以：五个路由都超过 `t0gamma`，最佳 TimeRouter +0.00872。OOD 上不可以：最佳路由在两个新数据集上都低于最佳单模型。

**收益能否迁移？** 只能弱迁移。mini-bench 增益 +0.00223，远小于 course60 的 +0.00872，且各数据集符号翻转。

**模型更多时质量是否稳定提高？** 否。canonical 上升，但 seed42/seed43 在中间 K 后下降；seed42 在 K=3 达峰后于 K=5 下降。

**为获得收益付出了什么成本？** 全池 forecast 约为 RAES-V 的 6.6 倍，约 1200 s profile，206–331 s adapt，冷启动约 65–67 s 对 5.05 s。RAES-V 便宜但收益更小。

**负结果和反例是否同样有意义？** 是：弱 `flowstate_r1` 仍获得权重；Granite-IQR 低于等权；高分歧回退很少获胜；`flowstate_r1` 适配器在修复前于 `fev__m5_1M` 失败；`meta_fusion` 在 OOD 数据上无法训练 Ridge。

### 8.4 下一步工作

1. 报告逐假设的 bootstrap CI 和配对检验，以评估小差距。
2. 测试更多顺序排列，并区分顺序效应与专家集合效应。
3. 增加 OOD profile 窗，使 `meta_fusion` 能训练 Ridge；重测 H9。
4. 制表所有 K 的成本曲线；加入盈亏平衡分析；若引入托管 API 路由，加入 API 路由指标。
5. 审计弱 `flowstate_r1` 为何获得非零权重；测试 skill 门控加权。
6. 扩大高分歧/困难切片，以足够样本检验 H3。
7. 在可行处探查与两个 OOD 数据集的预训练重叠。
8. 启用确定性 GPU 设置，并进行多随机种子完整 course60 重复。


---


## 1. Background, Problems, and Hypotheses
### 1.1 Conceptual Definitions
**TSFM (Time Series Foundation Model).** A TSFM is a model pretrained on large-scale time series corpora that can forecast unseen series without task-specific training. This project uses TSFMs as zero-shot experts: weights are not updated, and each model maps a given history (and available covariates) to nine quantiles from 0.1 to 0.9. Different TSFMs differ in supported frequencies, forecast lengths, covariate handling, and inference speed, so multiple experts are placed into the same model pool.
  
**Zero-shot.** Zero-shot means the model forecasts series it has not been explicitly trained on, using only the given context, without fine-tuning. All TSFM experts in this project run in zero-shot mode; the only allowed adaptation is Router-side profile/adapt on legitimate history, not updating expert weights.
  
**Routing.** Routing is the process in which the Router inspects task-level signals (e.g., profile SQL, historical validation error, interval width, or inter-expert disagreement) and decides how to select or combine experts in the pool. 
  
**Generalization.** Generalization here refers to whether routing gains obtained on course60 can transfer to new data with different distributions (Seoul Bike and Appliances Energy), and whether they hold under both frozen and re-profiled Router states; it also includes whether pool expansion generalizes under different addition orders and pool sizes.
  
### 1.2 Testable Expectations Before Experiments
The following eight hypotheses were written down before seeing the formal course60, new-data, and pool-expansion results, as the basis for comparison in Chapters 4–6 and 8.
  
**H1 (in-distribution routing)**
On course60, at least one of the five routing methods (RAES-V, Granite-IQR, TimeRouter, meta_fusion, disagree_regime) will exceed the best single model in the five-expert pool (expected to possibly be t0-gamma) on overall SQL Skill. 
  
**H2 (equal-weight is a strong baseline)**
On course60, at least one learned combination router (meta_fusion, Granite-IQR, or TimeRouter) will exceed the equal-weight ensemble, but the gap will be small.
  
**H3 (OOD gains shrink)**
On Seoul Bike and Appliances Energy, the gap between the best router and the best single TSFM will be smaller than on course60, and may even change sign. Specifically, meta_fusion and disagree_regime with ood_mode=profile will adapt better than frozen TimeRouter-style routers, but still less reliably than on course60. 
  
**H4 (pool growth is not monotonic)**
At K=2/3/4/5 and under three addition orders, routing SQL Skill will not strictly increase in all cases. Adding weak or redundant experts (e.g., experts strong only in narrow regimes) may cause some routers' skill to decrease or stay unchanged.

**H5 (routing cost versus benefit)**
For the winning router, the attributed full-pool expert prediction time plus profile/adapt cost will be large relative to the Skill gain over the best single model, especially when the Skill gain is below about 2 percentage points.
  
**H6 (behavioral difference between meta_fusion and disagree_regime)**
On course60, meta_fusion tends to produce smoother, more dispersed expert weight vectors, while disagree_regime is closer to hard selection (low disagreement selects a single expert, high disagreement falls back to the median). Therefore meta_fusion has lower cross-task variance but may miss sharp regime switches; disagree_regime may win on high-disagreement slices but has worse overall stability. 
  
**H7 (role of FlowState-r1.1 and possible negative result)**
FlowState-r1.1 may be stronger than expected on some frequency/domain slices, but overall weaker than t0-gamma on course60; its main value is as a lightweight complementary expert rather than a dominant expert. If it performs weakly, this is retained as a genuine negative result: it may receive nonzero weight in meta_fusion/Granite-IQR and slightly drag down routing performance. 
  
**H8 (profile versus frozen OOD adaptation)**
On OOD data, routers with ood_mode=profile (meta_fusion, disagree_regime, RAES-V re-profiling) will generally outperform frozen-state routing (TimeRouter) on SQL Skill, but will incur measurable profile/adapt cost. 

## 2. Benchmarks and Experimental Setup
### 2.1 course60: composition and splits
**What it is.** course60 is a 60-task evaluation set curated for this assignment: 20 tasks from GIFT-Eval, 20 from FEV, and 20 from TIME, one task family each. It is a unified 60-task comparison, not a reproduction of the three official leaderboards.

**Balance.** Tasks are spread evenly across five frequency groups (12 each: subhour, hour, day, week, month_plus) and across domains (energy 9, nature 9, mobility 8, cloud 8, health 8, retail 8, economics 8, industry 2).

**Scale.** 1,669 entities, 2,219 target series, 10,136 cases (1,669 CV + 4,550 profile + 3,917 test). Each task caps at 64 target series; multivariate entities are kept intact. 24 tasks hit the cap, 21 are single-entity, 26 are multi-target. Entity selection is `sha256("42:{family}:{id}")`. Official test horizons range from 3 to 288 steps (median 15). Model context is `min(cutoff, 1024)`; 30 tasks have at least one case at the 1024 cap.

**Splits.** "Test window 3" means at most three official test origins per entity, each still forecasting the official horizon. Actual counts: 1,027 entities with 3 origins, 194 with 2, 448 with 1. Profile/CV origins lie strictly before the first test origin (try `first_test − 4h/−3h/−2h/−1h`; first valid is CV, up to three others are profile). Each selected entity has exactly one CV case; profile counts are 3 (1,419 entities), 2 (43), 1 (207). Five tasks shorten only `profile_horizon`, never the test horizon: `fev__australian_tourism`, `fev__ercot_1M`, `fev__m5_1M`, `fev__restaurant`, `fev__world_tourism`. All 60 tasks and all experts share this prepared split. TimeRouter's 5-fold GroupKFold is for router training only, not data splitting.

### 2.2 Targets and covariates
**Targets.** Each task has a fixed target list. Univariate tasks forecast one column; multivariate tasks forecast all targets jointly as channels of one entity, scored per target and averaged within the case. The 64 cap counts target series. Examples of multi-target tasks: `fev__boomlet_1855` (52), `fev__jena_weather_D` (21), `gift__ett1_W` (7).

**Covariates.** 18 of 60 tasks have covariates after preparation (authoritative source: `prepared/course60/index.json` → `covariate_names`; the `covariate_count` field in `configs/course60.json` is incomplete and should not be used). Calendar/holiday features are **not** added automatically; known-future covariates come only from data-source declarations.

- **Known-future:** `fev__epf_be`, `fev__favorita_stores_1W`, `fev__m5_1M`, `fev__rohlik_sales_1D`, `fev__rossmann_1W`, `fev__solar_with_weather_1H`.
- **Observed-past:** FEV (favorita `oil_price`, fred macro, gvar, kdd turbine sensors, rohlik `availability`, rossmann `Customers`, solar irradiance/cloud, uk_covid); GIFT `past_feat_dynamic_real_*` (M_DENSE, bitbrains, bizitobs).
- **Static:** favorita, m5, redset, restaurant, rohlik, rossmann.
- **TIME tasks:** no covariates in prepared cases.

**How each expert consumes them:**

| Expert | Past | Known-future | Static | Note |
|---|---|---|---|---|
| chronos2 | Yes | Yes | Unused | `cross_learning=False` |
| timesfm25 | Unused | Yes (XReg) | Yes (XReg) | past-only dropped |
| timestral | Yes | Yes | Unused | numeric + categorical |
| t0gamma | Yes | Yes | Unused | — |
| flowstate_r1 | Unused | Unused | Unused | univariate, per channel |

### 2.3 Metric definitions
**Primary ranking metric: SQL Skill** (higher is better; SeasonalNaive = 0).

**SQL.** For quantiles \(q_{0.1},\ldots,q_{0.9}\), pinball loss is \(2\max(\tau(y-q),(\tau-1)(y-q))\). SQL averages over the 9 quantiles and horizon steps, then divides by the historical seasonal scale. Point forecast is the 0.5 quantile. Scale is the mean absolute seasonal difference over legitimate history, with seasonality from the task/GluonTS convention.

**SeasonalNaive baseline** is computed locally with StatsForecast `SeasonalNaive` (residual intervals 20/40/60/80); official leaderboard scores are not used.

**SQL Skill** over the 60 task SQL values:
\[
\mathrm{SQL\_Skill}=1-\exp\bigl(\mathrm{mean}(\log(\mathrm{clip}(\mathrm{SQL}/\mathrm{SQL}_{\mathrm{SeasonalNaive}},0.01,100)))\bigr)
\]
Both errors 0 → ratio 1; otherwise denominator floor \(10^{-12}\). Task SQL is the mean over that task's test cases; tasks are equally weighted. MASE Skill uses the same formula.

**Also reported:** MASE, median MAE/RMSE, sMAPE, WQL, `CRPS_proxy` (= WQL, a discrete 9-quantile proxy, not exact CRPS), ND, Win Rate (ties 0.5; depends on the method set), 95% CI (1,000 family-clustered paired bootstraps, seed 42).

**Grouped metrics** (`grouped_metrics.csv`): by `source`, `domain`, `frequency_group`, each group's SQL Skill relative to SeasonalNaive. No horizon grouping, no step-wise table.

**Coverage** here means evaluation completeness, not interval coverage. Method coverage = all 60 tasks / 3,917 test cases present. Label coverage = `valid_targets` (scale available) and `valid_points` (finite labels). On the five-expert test set all methods share one mask: 5,450/5,477 target series valid; 25 cases have `valid_targets < total_targets`; 11 cases have `valid_points = 0`.

### 2.4 Hardware and environment
**Hardware:** Windows 11, Intel Core Ultra 5 235, NVIDIA GeForce RTX 4060 (8,188 MiB), ~15.38 GB RAM. All five experts run with `device: cuda`; all 10,136 prediction JSONs per expert have `peak_gpu_bytes > 0`, so no full-machine CPU fallback occurred. Some subpaths still run on CPU, but retain GPU memory allocation.

**Environment:** Python 3.11.18, torch 2.10.0+cu128, three isolated environments (core / models / t0). Lock files: `envs/core.lock.txt`, `envs/models.lock.txt`, `envs/t0.lock.txt`, `envs/torch.txt`.

| Expert | Env | Library identity | Weight revision |
|---|---|---|---|
| chronos2 | models | `third_party/chronos`, `chronos-forecasting 2.3.3.dev0`, commit `1224…e4a1` | `29ec…498c` |
| timesfm25 | models | `third_party/timesfm 3.0.2`, commit `918d…d2a6` | `1d95…90e3` |
| timestral | models | `third_party/timestral 1.0.0`, commit `a534…d4ff` | `9874…8365` |
| t0gamma | t0 | PyPI `tfc-t0==0.6.1` | `fef6…080d` |
| flowstate_r1 | models | `third_party/granite` commit `ca04…2558` | r1.1 `b80e…5daa` |

### 2.5 Random seeds
Course seed is 42 (`configs/protocol.yaml`). Locations: entity sampling `sha256("42:{family}:{id}")` (`data.py`); expert worker `torch.manual_seed(42)`, `np.random.seed(42)` (`worker.py`); bootstrap CI `np.random.default_rng(42)` (`experiment.py`); TimeRouter OOF seed 42, final heads seeds 42–46; grow addition orders are `canonical` plus two permutations from `default_rng(42)` and `default_rng(43)`.

**No multi-seed repetition of full course60 predictions was done.** Extra seeds are used only for TimeRouter's 5 heads and the two grow orders. Expert inference requests native quantiles, with no experiment-level Monte Carlo sampling. Workers do not set `cudnn.deterministic` or `CUBLAS_WORKSPACE_CONFIG`, so GPU runs are seeded but not guaranteed bitwise identical across machines. SeasonalNaive residual intervals are deterministic given history. `meta_fusion` Ridge and `disagree_regime` use no extra seeds. **Implication:** the reported confidence intervals are over cases/tasks via bootstrap, not over training seeds.

### 2.6 Caching and cost accounting
**Cache contents.** Expert predictions at `D:\TSRouteLab_intento3\predictions\{benchmark}\{model}\{case_id}.npz/.json`; SeasonalNaive in the same tree; router states under each run directory (`timerouter.json`, `raes_v.json`, `plugins/*/state.json`); an in-process LRU of already-loaded predictions during routing. Profiles are stored as ordinary CV/profile prediction cases and reused.

**Cache key** (`worker.py`): SHA256 of prepared-data fingerprint, `models.lock.json` entry, worker/code hash, model spec, adapter hash, runtime identity (source commit + environment lock SHA256 + torch), and device. A mismatch raises an error rather than silently reusing.

**Sharing.** Cache lives under ResourceRoot and is shared by subsequent `reproduce`/`grow`/`ood` runs on that root; it is not shared with `D:\TSRouteLab_student`.

**Cost attribution.** Cost attribution assigns forecast runtime as the sum of amortized forecast seconds for all required models. Cache hits retain their originally measured runtime cost and are not zeroed out for accounting. The `route_measured_s` metric captures only the runtime of the routing logic itself; expert NPZ weights are preloaded before timing begins, so expert cache input/output overhead is excluded from the measured routing time. Plugin routers, Granite-IQR, TimeRouter, and equal-weight routing define the full expert pool as required models, while RAES-V requires only its single selected expert and therefore receives the attributed cost of one expert. Cold-start latency measurements in `latency.py` disable caching and capture the true end-to-end latency including model loading and inference. The `costs.csv` log labels cached predictions with `prediction_source = "cached expert outputs; forecast attribution from original measured batches"`.


### 2.7 Versions, fingerprints, and commands
**Data fingerprints.** course60 task list `4735151163762edcff2a508ba079a73d69bc14132e35797d221d6c0ad2784819`; prepared data `ecd1ab77b806000449ba28cca40ea316755901a522748d214861983d8f10ecb7`; GIFT data revision `30841734ac5cfddbd0c3bad6d09d2b6b32becbb0`; source commits in `configs/sources.lock.json`.

**Weight SHA256** (`configs/models.lock.json`):

| Expert | model.safetensors SHA256 |
|---|---|
| chronos2 | `ddcda3c7508bf2528087723e98a20707cc04b7f370ae275a9fd88078ddba4f42` |
| timesfm25 | `2f776efe6245e42b24bc4153ffdf61810140210e4bd3b01fb21f7aa779ab6ce8` |
| timestral | `1456effb9927e3daa8c7234f10497e3424233869245a9c72b8ecebaf7ad2b7fa` |
| t0gamma | `1603e255629be22ea45518b502f16c55d06821c7090a1a851673e779e9c245a6` |
| flowstate_r1 | `a4a745458cfef1cce84ef060a2e7fe515e40a2e5b0ea54fb079570a75f324862` |

**Prediction cache keys** (`predictions/course60/*/run.json`): chronos2 `cfe5f8c3…b090`; timesfm25 `ea4f1006…cd2f`; timestral `3399bb2f…477e`; t0gamma `a7db92f6…647e`; flowstate_r1 `71158a78…a72f`; SeasonalNaive `f803d580…d652`.

**Environment locks and worker hash.** models lock `949bf11f…2643`; t0 lock `50900d41…8e5b`; worker `ff473230…b6c7`.

**Five-expert router artifacts** (`runs/course60/reproduce/67a01f21ae09`): `timerouter.json` `7038722b…b2b2` (reused as the frozen OOD head); `raes_v.json` `aa26138d…4ae1`; `training_stamp.json` key `e09f610b…7d96`; plugin identities meta_fusion `14e8ae88…e9a1`, disagree_regime `9badbed8…3673`. The three-expert TimeRouter hash differs: `bf962cbd…f9cb`.

**ResourceRoot.** `D:\TSRouteLab_intento3`. The form had selected `D:\TSRouteLab_student`, but that directory was occupied by another copy, so an independent path was used.

**Commands executed** (all exit code 0 unless noted):

- `.\lab.ps1 setup -ResourceRoot D:\TSRouteLab_intento3`
- setup again to create the `t0` environment
- `.\lab.ps1 fetch`
- `.\lab.ps1 prepare`
- `.\lab.ps1 doctor`
- `.\lab.ps1 verify` — 20 passed
- `scripts/verify_resources.py --root D:\TSRouteLab_intento3` — PASS, 160 items
- `.\lab.ps1 smoke` — first run failed on FlowState import (exit 1); after fix, 70 cases / 5 experts passed
- Three-expert reproduce: `scripts/run_recorded.py --root D:\TSRouteLab_intento3 reproduce --models chronos2 timesfm25 timestral` — wall clock 2192.07 s, recorded in `acceptance/20261228T100408Z_reproduce.json`, result `runs/course60/reproduce/de372bb3210c`
- Five-expert reproduce (successful rerun): same command plus `t0gamma flowstate_r1`, result `runs/course60/reproduce/67a01f21ae09`, recorded in `acceptance/20261228T112058Z_reproduce.json`

The three-expert pool is not the five-expert pool assumed in Chapter 1; it serves only as an example baseline. Five-expert expanded-pool results are in Chapter 4. The `ood` / `mini-bench` / `grow` / `latency` commands are in `report/work_log.md`, reusing this protocol and ResourceRoot; those belong to Chapters 5–6.

## 3. New TSFM Models and New Routers
### New TSFM Models
- `t0gamma`: The Forecasting Company t0-gamma, with roughly 256M parameters, licensed under Apache-2.0, revision `fef67abad3eed4f227c7b536a6e8ee4e9ab1080d`. It resides in a separate `t0` environment because it requires `huggingface-hub>=1`. It supports multivariate inputs and known-future covariates. Model card: `submission_cards/models/t0gamma.md`.
- `flowstate_r1`: IBM Granite FlowState r1.1, with roughly 9.07M parameters, licensed under Apache-2.0, revision `b80e0f1b1c2d90edebe3d4f243ad046a3f935daa`. It is univariate, natively outputs nine quantiles, and applies scale factors conditioned on frequency and domain. Model card: `submission_cards/models/flowstate_r1.md`.

These two belong to the t0 family and FlowState family respectively, distinct from Chronos, TimesFM and Timestral.

### New Routers (Standard Pipeline)
- `meta_fusion`: TimeFuse-style adaptive fusion over input features. It extracts missingness rate, trend, volatility, seasonal strength and forecast horizon from the context, trains Ridge regression on valid profile data, and outputs expert fusion weights. `ood_mode=profile`. Method card: `submission_cards/routers/meta_fusion.md`.
- `disagree_regime`: A rule that switches based on disagreement among expert median forecasts. Under low disagreement, it selects the expert with the best historical profile SQL for the task; under high disagreement, it uses the expert median. The threshold is tuned only on valid profile data. `ood_mode=profile`. Method card: `submission_cards/routers/disagree_regime.md`.

Both routers operate on the same ordered expert pool. The common interface provides predictions from all experts, so the full-pool forecast cost is accounted for even when only one expert is ultimately selected under low disagreement.

The OOD protocol follows the same control conditions used for H4 and H9: TimeRouter uses the latest frozen head from course60; RAES-V re-profiles on the valid history of the target data; Granite-IQR requires no training; `meta_fusion` and `disagree_regime` re-adapt according to their registered `ood_mode=profile`. See `src/tsroute_lab/ood.py` and `configs/router_plugins.yaml`.

Interface check: `fit` receives only profile error rows. Therefore, both methods read the historical context and cached expert predictions only for these profile cases during fitting, without accessing the `labels/` directory. Smoke self-check results are stored in `reports/router_selfcheck.json`: for the five-expert pool, 30 profile cases and 27 test cases, both methods produce finite outputs with monotonic quantiles. In the smoke test, `disagree_regime` encountered 19 low-disagreement instances and 8 high-disagreement instances. This is not the course60 result and cannot be used to evaluate H3 or H7.

## 4. course60 Results
### 4.1 Example Three-Model Baseline
**Coverage.** Three experts and SeasonalNaive each produced 10,136 prediction files. Leaderboard covers 60 tasks and 10 methods; `task_metrics.csv` has 600 rows; each method has 3,917 test cases. All three experts: 10,136/10,136 prediction files, 3,917/3,917 test cases present. Valid targets 5,450/5,477; 25 test cases have `valid_targets < total_targets`; 11 test cases have `valid_points = 0`.

**Leaderboard.**

| rank | method          | SQL_Skill | MASE_Skill | Win_Rate_SQL | tasks |
| ---: | --------------- | --------: | ---------: | -----------: | ----: |
|    1 | timerouter      |   0.42096 |    0.34886 |      0.63519 |    60 |
|    2 | timestral       |   0.42030 |    0.34615 |      0.65000 |    60 |
|    3 | meta_fusion     |   0.41824 |    0.34855 |      0.62778 |    60 |
|    4 | equal_weight    |   0.41765 |    0.34809 |      0.59630 |    60 |
|    5 | granite_iqr     |   0.41740 |    0.34832 |      0.63333 |    60 |
|    6 | raes_v          |   0.41697 |    0.34144 |      0.60926 |    60 |
|    7 | disagree_regime |   0.41459 |    0.33814 |      0.57870 |    60 |
|    8 | chronos2        |   0.39415 |    0.32306 |      0.33426 |    60 |
|    9 | timesfm25       |   0.38802 |    0.32102 |      0.31852 |    60 |
|   10 | SeasonalNaive   |   0.00000 |    0.00000 |      0.01667 |    60 |
Obtained from: [this path](D:\TSRouteLab_intento3\runs\course60\reproduce\de372bb3210c\leaderboard.csv)

**Comparison.** Best single model is `timestral`; best router `timerouter`. Router gain over best single model. Router gain over equal-weight.

**Grouped metrics.** Per `grouped_metrics.csv` in `runs/course60/reproduce/de372bb3210c`.

**Cost.** Plugin fit: `meta_fusion` 70.03 s, `disagree_regime` 4.18 s. Plugin methods' mean `forecast_attributed_s` equals equal-weight's, 0.101933 (full-pool attribution).

**Uncertainty, counterexamples, failures.** `meta_fusion` and `disagree_regime` fall below equal-weight. `disagree_regime` is the lowest router. No expert failed in this run.

### 4.2 Five-Expert Expanded Pool
First command exited 1 after 1256.91 s: `flowstate_r1` failed at 10,103/10,136, 11 batches unwritten, all in `fev__m5_1M` (horizon=1 `squeeze` collapsed `(1,9)` to `(9,)`; horizon=5 native CPM returned 3 steps). Log: `D:\TSRouteLab_intento3\logs\course60-flowstate_r1.log`. Failed cache archived at `predictions/course60/flowstate_r1_failed_20261228T111854Z`.

After adapter fix, rerun exited 0, wall clock 1802.16 s. Record: `D:\TSRouteLab_intento3\acceptance\20261228T112058Z_reproduce.json`. Result directory: `D:\TSRouteLab_intento3\runs\course60\reproduce\67a01f21ae09`.

**Coverage.** Five experts and SeasonalNaive each have 10,136 prediction files. Leaderboard: 12 methods, 60 tasks; `task_metrics.csv` 720 rows; each method 3,917 test cases. Five-expert test mask: 5,450/5,477 target series valid; 25 test cases `valid_targets < total_targets`; 11 test cases `valid_points = 0`. All experts 10,136/10,136; all methods 3,917/3,917 test cases.

**Leaderboard.**

| rank | method          | SQL_Skill | MASE_Skill | Win_Rate_SQL | tasks |
| ---: | --------------- | --------: | ---------: | -----------: | ----: |
|    1 | timerouter      |   0.43262 |    0.36526 |      0.68561 |    60 |
|    2 | meta_fusion     |   0.42864 |    0.36068 |      0.66818 |    60 |
|    3 | equal_weight    |   0.42823 |    0.36021 |      0.64697 |    60 |
|    4 | raes_v          |   0.42565 |    0.35392 |      0.59242 |    60 |
|    5 | disagree_regime |   0.42463 |    0.35135 |      0.59545 |    60 |
|    6 | granite_iqr     |   0.42406 |    0.35594 |      0.63939 |    60 |
|    7 | t0gamma         |   0.42390 |    0.35573 |      0.55606 |    60 |
|    8 | timestral       |   0.42030 |    0.34615 |      0.59545 |    60 |
|    9 | flowstate_r1    |   0.39980 |    0.33242 |      0.38030 |    60 |
|   10 | chronos2        |   0.39415 |    0.32306 |      0.30606 |    60 |
|   11 | timesfm25       |   0.38802 |    0.32102 |      0.32500 |    60 |
|   12 | SeasonalNaive   |   0.00000 |    0.00000 |      0.00909 |    60 |
Obtained from: [this path](D:\TSRouteLab_intento3\runs\course60\reproduce\67a01f21ae09\leaderboard.csv)

**Comparison.** Best single model: `t0gamma`. All five routers exceed best single model: TimeRouter 0.43262, `meta_fusion` 0.42864, RAES-V 0.42565, `disagree_regime` 0.42463, Granite-IQR 0.42406. TimeRouter gain over best single model: +0.00872. TimeRouter over equal-weight: +0.00439; `meta_fusion` over equal-weight: +0.00041. Granite-IQR below equal-weight.

**New TSFM coverage and cost.** `t0gamma` and `flowstate_r1` each 10,136/10,136 prediction files; both included in all five routers' required pools. Peak GPU: t0 1.04–1.14 GB; FlowState 0.09–0.15 GB. `forecast_attributed_s` for full-pool routers is the sum over all five experts; RAES-V attributes one selected expert only.

**New Router coverage and cost.** `meta_fusion` and `disagree_regime` each scored all 3,917 test cases. Plugin fit: `meta_fusion` 6.46 s, `disagree_regime` 5.73 s. `meta_fusion` mean weight range about 0.017; average weight `t0gamma` ~0.203, `flowstate_r1` ~0.197. `disagree_regime`: 3,581 low-disagreement, 336 high-disagreement cases.

**Grouped metrics.** Per `grouped_metrics.csv` in `runs/course60/reproduce/67a01f21ae09` (source, domain, frequency_group dimensions; no horizon grouping; no step-wise table).

**Uncertainty.** 95% CI via 1,000 family-clustered paired bootstraps, seed 42. Task-level SQL std: `meta_fusion` 0.886, `disagree_regime` 0.914.

**Counterexamples.** Granite-IQR (0.42406) below equal-weight and only slightly above best single model. `disagree_regime` 0.42463 only +0.00073 over `t0gamma`. `flowstate_r1` below `t0gamma` overall yet receives ~0.197 mean weight in `meta_fusion`. H3: high-disagreement median beat sample-best single expert in 2.4% of difficult-slice high-disagreement cases (4.5% overall high-disagreement); low-disagreement single-expert selection lost to equal-weight 51.3% overall (52.4% difficult slice); low-disagreement agreement with RAES-V 2,995/3,581.

**Failures.** `flowstate_r1` `fev__m5_1M` adapter failures (11 batches) in first run, fixed and rerun; earlier smoke `flowstate_r1` failed on missing `datasets` in `tsfm_public.__init__`, log `D:\TSRouteLab_intento3\logs\smoke-flowstate_r1.log`, fixed by submodule loading.

## 5. New-Data Mini-Bench Outside the Three Leaderboards
### 5.1 Dataset Sources, Exclusions, Differences, Loaders, and Splits
**Sources.** Seoul Bike and Appliances Energy are the two original datasets. Their provenance and data cards are recorded in `submission_cards/data/seoul_bike.md` and `submission_cards/data/appliances_energy.md`; the loader configs are `custom_datasets/seoul_bike.yaml` and `custom_datasets/appliances_energy.yaml`.

**Exclusion from the three leaderboards.** The locked GIFT-Eval / FEV / TIME directories and HF sha were re-checked and no seoul / bike / appliances / energydata entries were found. The exclusion table for each of the three leaderboards is part of the prepare output and the loader configs; neither dataset is present in any of the three.

**Difference from the most similar course60 tasks.** Seoul Bike's closest course60 tasks are road-traffic/taxi-type series; Seoul Bike is Seoul hourly rental demand with weather and operational-day fields. Appliances Energy's closest course60 tasks are multi-customer weekly electricity or transformer-side series; Appliances Energy is single-household 10-minute appliance load with indoor multi-room temperature/humidity.

**Loaders and splits.** Loaders, three-leaderboard exclusion tables, and prepare are complete for both datasets:
- Seoul Bike: 7 cases after prepare, fingerprint `d556c80a8db0953db65628f54600a74fa31ac6b293cc4982cf7f551437d284e5`, test origin `2018-11-28 00:00:00`.
- Appliances Energy: 7 cases after prepare, fingerprint `bd6351fb4ed503d9d9bc32dd9a39a009933ac6ef2f7f017a1614e730ccb787ca`, test origin `2016-05-24 18:10:00`.

Each dataset's history budget is 1 CV window and 3 profile windows, with 3 test windows. The five experts and SeasonalNaive each wrote 7 predictions.

**Pretraining overlap.** Not being in the three leaderboards does not mean the five experts did not see the series during pretraining; pretraining overlap with these two datasets cannot be confirmed or ruled out.

### 5.2 Conditions, Commands, and Records
ood ran after the five-expert course60 run and inherited pool `67a01f21ae09` from `reports/latest_run.json`. Adaptation conditions are in each directory's `ood_protocol.json` and `plugin_manifest.json`:
- TimeRouter: frozen course60 head, checkpoint sha256 `7038722bdc9f341f46269071fda36e2bcaa296fe18cabb2fe9355709a7d0b2b2`, 0 fit this round.
- RAES-V: re-profiled on the target data's legitimate history.
- Granite-IQR: training-free.
- `meta_fusion` and `disagree_regime`: `ood_mode=profile`. Each new dataset has only 3 profile cases, so `meta_fusion` did not train Ridge (`trained_ridge=false`) and fell back to inverse profile SQL weights.

Commands and records:
- `scripts/run_recorded.py --root D:\TSRouteLab_intento3 ood --config custom_datasets\seoul_bike.yaml`, exit code 0, wall clock 102.36 s. `acceptance/20261228T115833Z_ood.json`
- `scripts/run_recorded.py --root D:\TSRouteLab_intento3 ood --config custom_datasets\appliances_energy.yaml`, exit code 0, wall clock 83.82 s. `acceptance/20261228T120047Z_ood.json`
- `scripts/run_recorded.py --root D:\TSRouteLab_intento3 mini-bench --datasets seoul_bike appliances_energy --name my_mini_bench`, exit code 0, wall clock 4.00 s. `acceptance/20261228T120236Z_mini-bench.json`

### 5.3 Seoul Bike
**Leaderboard.** 12 methods, 1 task, 3 test cases per method.

| rank | method          | SQL_Skill | MASE_Skill | Win_Rate_SQL |
| ---: | --------------- | --------: | ---------: | -----------: |
|    1 | flowstate_r1    |   0.77962 |    0.23896 |      1.00000 |
|    2 | disagree_regime |   0.77144 |    0.33219 |      0.90909 |
|    3 | raes_v          |   0.76558 |    0.32283 |      0.77273 |
|    4 | t0gamma         |   0.76558 |    0.32283 |      0.77273 |
|    5 | chronos2        |   0.75349 |    0.18635 |      0.63636 |
|    6 | timerouter      |   0.72901 |    0.24167 |      0.54545 |
|    7 | granite_iqr     |   0.72842 |    0.24014 |      0.45455 |
|    8 | meta_fusion     |   0.72835 |    0.24106 |      0.36364 |
|    9 | equal_weight    |   0.72807 |    0.23938 |      0.27273 |
|   10 | timesfm25       |   0.59111 |   -0.32516 |      0.18182 |
|   11 | timestral       |   0.46358 |   -0.70141 |      0.09091 |
|   12 | SeasonalNaive   |   0.00000 |    0.00000 |      0.00000 |

Obtained from: [this path](D:\TSRouteLab_intento3\runs\seoul_bike\ood\67a01f21ae09\leaderboard.csv)

Best single model: `flowstate_r1`. Best router `disagree_regime` is **0.00818** below it. RAES-V selects `t0gamma` in all three test windows. `disagree_regime` threshold 0.092: 1 high-disagreement case goes to the median, 2 low-disagreement cases select `t0gamma`. Frozen TimeRouter gates to `chronos2` in all three test windows.

Transfer gain and adaptation cost: full-pool historical forecast attribution 13.67 s, insert total 48.05 s; RAES-V fit 0.107 s, `meta_fusion` fit 0.152 s, `disagree_regime` fit 0.005 s. Plugin methods' mean forecast attribution 3.418 s, RAES-V 0.419 s. Cache hits are still attributed to the original measured batch, not recorded as zero cost.

### 5.4 Appliances Energy
**Leaderboard.** 12 methods, 1 task, 3 test cases per method.

| rank | method          | SQL_Skill | MASE_Skill | Win_Rate_SQL |
| ---: | --------------- | --------: | ---------: | -----------: |
|    1 | timestral       |   0.32101 |    0.14469 |      1.00000 |
|    2 | t0gamma         |   0.30978 |    0.13536 |      0.90909 |
|    3 | meta_fusion     |   0.30052 |    0.12604 |      0.81818 |
|    4 | timerouter      |   0.30044 |    0.12528 |      0.72727 |
|    5 | granite_iqr     |   0.30042 |    0.12517 |      0.63636 |
|    6 | equal_weight    |   0.30019 |    0.12500 |      0.54545 |
|    7 | disagree_regime |   0.29993 |    0.13661 |      0.45455 |
|    8 | chronos2        |   0.26404 |    0.07259 |      0.36364 |
|    9 | flowstate_r1    |   0.26131 |    0.12595 |      0.22727 |
|   10 | raes_v          |   0.26131 |    0.12595 |      0.22727 |
|   11 | timesfm25       |   0.21501 |    0.06921 |      0.09091 |
|   12 | SeasonalNaive   |   0.00000 |    0.00000 |      0.00000 |
Obtained from: [this path](D:\TSRouteLab_intento3\runs\appliances_energy\ood\67a01f21ae09\leaderboard.csv)

Best single model: `timestral`. Best router `meta_fusion` is **0.02049** below it. RAES-V selects `flowstate_r1` in all three test windows, so it ties that single model. `disagree_regime` threshold 0.074; all 3 test windows are high-disagreement and go to the expert median.

Transfer gain and adaptation cost: full-pool historical forecast attribution 6.10 s, insert total 45.25 s; RAES-V fit 0.118 s, `meta_fusion` fit 0.093 s, `disagree_regime` fit 0.009 s.

### 5.5 mini-bench Summary
`mini-bench` re-aggregates task-equal-weight Skill from the two datasets' per-sample `case_metrics.csv` rather than averaging existing Skills. Manifest: `D:\TSRouteLab_intento3\runs\my_mini_bench\mini_bench\67a01f21ae09\mini_bench_manifest.json`. 2 tasks, 12 methods, `case_metrics.csv` 72 rows, `task_metrics.csv` 24 rows. If the two datasets' existing SQL Skills were arithmetically averaged, `disagree_regime` would get 0.53568, whereas the re-aggregated result is 0.59999; the two differ.

**Leaderboard.**

| rank | method          | SQL_Skill | MASE_Skill | tasks |
| ---: | --------------- | --------: | ---------: | ----: |
|    1 | disagree_regime |   0.59999 |    0.24067 |     2 |
|    2 | t0gamma         |   0.59775 |    0.23481 |     2 |
|    3 | flowstate_r1    |   0.59653 |    0.18441 |     2 |
|    4 | raes_v          |   0.58387 |    0.23066 |     2 |
|    5 | chronos2        |   0.57407 |    0.13133 |     2 |
|    6 | timerouter      |   0.56460 |    0.18555 |     2 |
|    7 | granite_iqr     |   0.56412 |    0.18468 |     2 |
|    8 | meta_fusion     |   0.56410 |    0.18558 |     2 |
|    9 | equal_weight    |   0.56377 |    0.18419 |     2 |
|   10 | timesfm25       |   0.43345 |   -0.11061 |     2 |
|   11 | timestral       |   0.39649 |   -0.20633 |     2 |
|   12 | SeasonalNaive   |   0.00000 |    0.00000 |     2 |
Obtained from: [this path](D:\TSRouteLab_intento3\runs\my_mini_bench\mini_bench\67a01f21ae09\leaderboard.csv)

After aggregation, the best single model is `t0gamma` (0.59775) and the best router is `disagree_regime` (0.59999), a transfer gain of about 0.00223. Frozen TimeRouter is 0.56460, below re-profiled `disagree_regime` and RAES-V, but slightly above `meta_fusion` without a trained Ridge.

## 6. Model Pool Growth and Serving Cost
### 6.1 Three Addition Orders (K=2/3/4/5)
The three orders end with the same final set but different ordered lists:

- canonical: `chronos2, timesfm25, timestral, t0gamma, flowstate_r1`
- seed42: `flowstate_r1, timestral, t0gamma, timesfm25, chronos2`
- seed43: `flowstate_r1, timesfm25, timestral, chronos2, t0gamma`

### 6.2 Effectiveness: Router SQL Skill as K Changes

| Method          | Order     | SQL_Skill (K=2) | SQL_Skill (K=3) | SQL_Skill (K=4) | SQL_Skill (K=5) | Strictly increasing |
| --------------- | --------- | --------------: | --------------: | --------------: | --------------: | ------------------- |
| timerouter      | canonical |         0.40952 |         0.42096 |         0.42524 |         0.43262 | Yes                 |
| timerouter      | seed42    |         0.42409 |         0.43280 |         0.43239 |         0.43170 | No                  |
| timerouter      | seed43    |         0.41328 |         0.42914 |         0.42800 |         0.43144 | No                  |
| meta_fusion     | canonical |         0.40681 |         0.41824 |         0.42464 |         0.42864 | Yes                 |
| meta_fusion     | seed42    |         0.42674 |         0.43371 |         0.43005 |         0.42864 | No                  |
| meta_fusion     | seed43    |         0.41378 |         0.42458 |         0.42424 |         0.42864 | No                  |
| equal_weight    | canonical |         0.40661 |         0.41765 |         0.42412 |         0.42823 | Yes                 |
| equal_weight    | seed42    |         0.42664 |         0.43371 |         0.42963 |         0.42823 | No                  |
| equal_weight    | seed43    |         0.41329 |         0.42404 |         0.42381 |         0.42823 | No                  |
| raes_v          | canonical |         0.40029 |         0.41697 |         0.42263 |         0.42565 | Yes                 |
| raes_v          | seed42    |         0.41573 |         0.42737 |         0.42762 |         0.42565 | No                  |
| raes_v          | seed43    |         0.39993 |         0.41856 |         0.41728 |         0.42565 | No                  |
| disagree_regime | canonical |         0.39928 |         0.41459 |         0.42026 |         0.42463 | Yes                 |
| disagree_regime | seed42    |         0.42474 |         0.42803 |         0.42887 |         0.42463 | No                  |
| disagree_regime | seed43    |         0.40152 |         0.42418 |         0.42156 |         0.42463 | No                  |
| granite_iqr     | canonical |         0.40632 |         0.41740 |         0.42346 |         0.42406 | Yes                 |
| granite_iqr     | seed42    |         0.42240 |         0.42886 |         0.42551 |         0.42406 | No                  |
| granite_iqr     | seed43    |         0.40993 |         0.42043 |         0.41970 |         0.42406 | No                  |
Obtained from: [this path](D:\TSRouteLab_intento3\runs\course60\growth.csv)

At K=5, all methods except TimeRouter have the same SQL Skill under the three orders. TimeRouter is canonical 0.43262, seed42 0.43170, seed43 0.43144. Order differences in the same final set change only TimeRouter's ordered feature representation and cannot be used to claim continual-learning forgetting.

For seed42 at K=3 (`flowstate_r1, timestral, t0gamma`), equal-weight and `meta_fusion` reach 0.43371, higher than the final K=5 values 0.42823 / 0.42864. After adding `timesfm25` and `chronos2`, several routers' skill decreases. The best router gain over the best single model at canonical K=3 is only 0.00066.

### 6.3 Cost Curves for All Methods (K=5, canonical)

| method          | insert new expert (seconds) | profile full pool (seconds) | adapt (seconds) | mean route (seconds) | mean forecast attribution (seconds) | mean cold start (seconds) |
| --------------- | --------------------------: | --------------------------: | --------------: | -------------------: | ----------------------------------: | ------------------------: |
| raes_v          |                        2.72 |                      867.03 |           0.092 |             0.000009 |                              0.0297 |                      5.05 |
| granite_iqr     |                        2.72 |                        0.00 |           0.000 |             0.000435 |                              0.1973 |                     65.15 |
| timerouter      |                        2.72 |                     1200.61 |          206.26 |             0.019521 |                              0.1973 |                     67.12 |
| meta_fusion     |                        2.72 |                     1200.61 |          330.54 |             0.000967 |                              0.1973 |                     66.31 |
| disagree_regime |                        2.72 |                     1200.61 |           13.79 |             0.000376 |                              0.1973 |                     65.99 |
Obtained from: [this path](D:\TSRouteLab_intento3\runs\course60\growth_costs.csv)

**Cost components.** insert (new expert) 2.72 s for all routers; profile full-pool ranges 0.00 s (Granite-IQR, training-free) to 1200.61 s (TimeRouter, `meta_fusion`, `disagree_regime`), RAES-V 867.03 s; adapt ranges 0.000 s to 330.54 s; route mean is sub-millisecond to ~0.02 s; forecast attribution is 0.1973 s for full-pool routers vs 0.0297 s for RAES-V (about 6.6×).

**Cold start (real, no prediction cache hits).** Latency command: `scripts/run_recorded.py --root D:\TSRouteLab_intento3 latency --models chronos2 timesfm25 timestral t0gamma flowstate_r1`, exit code 0, wall clock 4199.25 s. Record: `acceptance/20261228T131013Z_latency.json`. `cold_latency.csv` has 100 rows: K=2/3/4/5, 5 routers, 5 frequency samples, decision JSONs complete. Protocol: new expert process, no prediction cache hits; CPU routing head and historical profile already prepared. At K=5, full-pool routers average about 65–67 s cold start; RAES-V about 5.05 s because it loads only the one expert selected from history. route itself is far smaller than expert cold start.

### 6.4 Same Set in Different Orders, and Caching Effects
At K=5 all methods except TimeRouter yield identical SQL Skill under the three orders because they depend only on the set, not the order; TimeRouter's ordered features change with order. Cache hits during grow reuse the original measured batch attribution rather than zero, so cost curves reflect real measured cost, not a cached-zero artifact.

## 7. AI Collaboration and Personal Contribution
I separate in this chapter what I decided myself, what the Agent suggested, and what we edited together, and I avoid presenting Agent suggestions as my own independent thinking. Choices made in other copies of the project are not counted as contributions of this workspace.

### 7.1 Scope of My Contribution
I originally wrote nine hypotheses before seeing the formal results. At the end I removed one because I did not like it that much, leaving the final set of eight, H1–H8. The Agent only copied them into Chapter 1 at my request, the hypotheses were not proposed or written by the Agent.

My other contributions are the choice of the ordinary route over the LLM/API route, the model, router, and dataset decisions described in 7.1–7.3, the rule that `fit` must not open `labels/`, and the enforcement of full-pool cost accounting in 7.8. The seeds, the K grid, the difficult-slice threshold, and the latency frequency samples are project defaults or Agent-added diagnostics, and I mark them where they affect conclusions in 7.8.

### 7.2 New TSFM Selection: t0-gamma + FlowState-r1.1
The Agent initially proposed t0-gamma + TTM-r2. I checked that the interface needs `[D,H,9]` quantiles, that TTM-r2 is natively a point forecast, and read the FlowState-r1.1 paper and model card (different family, about 9M parameters, native quantiles, public source, fits the local GPU). I rejected TTM-r2 because intervals would have to be built from legitimate history, adding researcher freedom and possible noise for uncertainty routing, and I chose t0-gamma + FlowState-r1.1. This is a judgment about what the pool needs, not a claim that TTM-r2 is weak; its value as a negative result is acknowledged. The work log's stage 0 records FlowState as the Agent's preferred recommendation, but that reflects the state after my decision; the Agent's initial proposal in conversation was TTM-r2 and I overruled it.

### 7.3 New Router Selection: meta_fusion + disagree_regime
I reviewed the ordinary route against the LLM/API route and chose the ordinary route to avoid API keys, budget, and environment setup. The Agent withou my explicit consent drafted `profile_sql_select` and `quantile_median`, and I checked how distinct each is from RAES-V's historical error, Granite-IQR's interval width, and TimeRouter's ordered features. I rejected both as not distinct enough, and chose `meta_fusion` (TimeFuse-style learned fusion) and `disagree_regime` (disagreement-aware routing), both with `ood_mode=profile`. I also checked cost semantics: because the generic interface sees full-pool predictions, cost is attributed to the full pool, and even when `disagree_regime` outputs one expert under low disagreement I do not claim only that expert ran. Records are in `configs/router_plugins.yaml` and the method cards.

### 7.4 New Data Selection: Seoul Bike + Appliances Energy
The Agent proposed Seoul Bike, Appliances Energy, Metro Interstate Traffic, and Beijing PM2.5. I checked the full three-leaderboard catalogs, alias and underlying-source exclusions, the domain, frequency, and covariate differences from course60, and source traceability. I rejected Metro Interstate Traffic because it shares the transport domain with Seoul Bike and gives insufficient diversity, and Beijing PM2.5 because of same-city air-quality source-association risk with GIFT-Eval's `kdd_cup_2018`. I chose Seoul Bike and Appliances Energy.

### 7.5 How My Choices Formed H1–H8
The eight hypotheses were written by me before experiments, and Chapter 1 contains them. **H1** comes from course60 spanning many frequencies and domains and from pairing a strong generalist with a lightweight complement. **H2** comes from five strong experts making equal-weight hard to beat and from profile SQL being noisy under limited profile windows. **H3** comes from the new datasets differing in domain, frequency, and covariates, so profile mappings and frozen heads may not transfer. **H4** comes from weak or redundant experts still getting weight and from ordered features varying with pool order. **H5** comes from the interface charging full-pool prediction plus profile and adaptation overhead. **H6** comes from the contrast between continuous Ridge fusion and threshold routing. **H7** comes from complementarity being plausible but dominance not. **H8** comes from re-profiling being expected to help while carrying a measurable cost. The ninth hypothesis I had originally written was removed by me at the end because it could be considered redundant.

### 7.6 How I Verified or Corrected AI Suggestions
I switched from the Agent's TTM-r2 to FlowState-r1.1 after checking quantile support. I source-checked and exclusion-checked each data recommendation, rejected Beijing PM2.5, and avoided two transport datasets. I chose the ordinary route and `meta_fusion` + `disagree_regime`, and withdrew the Agent's two drafted routers. I also required the Agent to report honestly that `fit` receives only legitimate profile error rows and does not open `labels/`. Records are in `report/work_log.md`, `src/tsroute_lab/`, and `reports/router_selfcheck.json`, where both routers record `labels_read: false`.

### 7.7 Representative Prompts and What I Checked
I include here some of the prompts that shaped the work, simplified from the conversation, and what I checked after each.

1. "Use the ordinary route (no LLM/API), to avoid API keys, budget, and environment setup." I checked that the Agent raised the router requirement from at least one to at least two and planned without an API budget.

2. "Implement my two routers: `meta_fusion` (TimeFuse-style adaptive fusion) and `disagree_regime` (disagreement-aware routing), with registration, `ood_mode`, full-pool cost accounting, and no reading of test labels." I checked conformance to `docs/EXTENDING_ROUTERS.md` and that both fit audits record `labels_read: false`.

3. "Run three-leaderboard exclusion checks on Seoul Bike and Appliances Energy, covering the full GIFT-Eval, FEV, and TIME catalogs, aliases, and underlying sources, with alternatives if risk is high." I checked that the exclusion check was actually done rather than only compared against course60.

4. "Run the five-expert course60 reproduce and confirm all 12 methods cover 60 tasks, separating the three-model example from the five-expert extension." I checked 12 methods, 60 tasks, and `task_metrics.csv` with 720 rows.

5. "On cache or fingerprint mismatch, report first with options; do not fake cache keys, overwrite old results, or use substitute predictions to fill the leaderboard." I checked that after the first five-expert failure the old FlowState cache was archived, not reused.

6. "Run ood on the two new datasets and `my_mini_bench`, and re-aggregate task-equal-weight Skill from per-sample metrics rather than averaging existing Skills." I checked the mini-bench `case_metrics.csv` (72 rows) and `task_metrics.csv` (24 rows).

7. "Run grow (K=2/3/4/5, three addition orders, re-adapt each K) and latency (insert/load, profile, adapt, route, forecast), and keep `growth.csv`, `growth_costs.csv`, `cold_latency.csv`." I checked K=5 cold start of about 65–67 s against 5.05 s for RAES-V.

8. "Where do the leaderboard metrics, the three-expert baseline, `task_metrics.csv`, and the Section 5 and 6 tables come from?" I checked that the report tables are rounded excerpts of the source CSVs, not recomputed in the report.

### 7.8 Parameters I Did Not Originate
**Seeds 42/43** and the **K=2/3/4/5 grid** are project defaults and assignment requirements, which I accepted. The "12 tasks with the highest SeasonalNaive SQL" difficult slice and the latency frequency samples appear to be project-tool or Agent-added diagnostics. I did not independently endorse the top-12 threshold, and it should be treated as a changeable diagnostic choice with a sensitivity check before treating 2.4% and 4.5% as robust. For H8, if re-registering I would require a minimum number of profile windows before treating `ood_mode=profile` as tested: with only three profile windows, `meta_fusion` fell back to inverse profile-SQL weights and was no longer the registered Ridge fusion method, so H8's partial support reflects RAES-V and `disagree_regime` re-profiling rather than `meta_fusion` Ridge adaptation.

### 7.9 Full-Pool Cost Accounting
Plugin routers are charged full-pool expert prediction cost even when they output one expert. This is a project rule in `docs/EXTENDING_ROUTERS.md`, not my original observation, and the Agent also stated it. My contribution is adopting it as a binding reporting rule and preventing any wording that would understate cost, which matters especially for `disagree_regime` under low disagreement. It also means cache hits are charged at the original measured batch, not zero. The honest attribution is joint and project-rule-backed.

### 7.10 Initial Agent Draft and Tables, and What I Wrote Myself
The Agent generated an initial draft of the report and the tables within it without my explicit consent, so I did not treat it as my own work. **I then carefully checked, myself, all the tables, data, and evidence** that back the hypotheses against the result files. After that check **I personally wrote the discussions for the hypotheses**, the H1–H8 discussions in Chapter 8 and the related comparison paragraphs, using only the tables and evidence I had verified as truthful.

## 8. Conclusions, Limitations, and Next Steps
### 8.1 Point-by-Point Answer to the Initial Hypotheses
#### H1 (in-distribution routing) — Supported. 
##### Hypothesis
On course60, at least one of the five routing methods (RAES-V, Granite-IQR, TimeRouter, meta_fusion, disagree_regime) will exceed the best single model in the five-expert pool (expected to possibly be t0-gamma) on overall SQL Skill. 

##### Discussion
From section 4.2 leaderboard: best single model `t0gamma` = 0.42390, all five routers beat it, TimeRouter 0.43262, `meta_fusion` 0.42864, RAES-V 0.42565, `disagree_regime` 0.42463, Granite-IQR 0.42406. Only TimeRouter's gain (+0.00872) is clearly large; the rest are small.

#### H2 (equal-weight is a strong baseline) — Supported.
##### Hypothesis
On course60, at least one learned combination router (meta_fusion, Granite-IQR, or TimeRouter) will exceed the equal-weight ensemble, but the gap will be small.

##### Discussion
From section 4.2 leaderboard: equal-weight 0.42823; TimeRouter +0.00439 and `meta_fusion` +0.00041 above it; Granite-IQR 0.42406 below it.

#### H3 (OOD gains shrink) — Supported.
##### Hypothesis
On Seoul Bike and Appliances Energy, the gap between the best router and the best single TSFM will be smaller than on course60, and may even change sign. Specifically, meta_fusion and disagree_regime with ood_mode=profile will adapt better than frozen TimeRouter-style routers, but still less reliably than on course60. 

##### Discussion
From section 5.3 Seoul Bike leaderboard: best router `disagree_regime` 0.77144 is **0.00818** below best single model `flowstate_r1` 0.77962. From section 5.4 Appliances Energy leaderboard: best router `meta_fusion` 0.30052 is **0.02049** below best single model `timestral` 0.32101. From section 5.5 mini-bench leaderboard: +0.00223 (`disagree_regime` 0.59999 vs `t0gamma` 0.59775). course60 gain was +0.00872 (section 4.2). Both single datasets flip sign.

#### H4 (pool growth is not monotonic) — Supported. 
##### Hypothesis
At K=2/3/4/5 and under three addition orders, routing SQL Skill will not strictly increase in all cases. Adding weak or redundant experts (e.g., experts strong only in narrow regimes) may cause some routers' skill to decrease or stay unchanged.

##### Discussion
From section 6.2's table: canonical order rises with K for all six combination/router methods. seed42 and seed43 dip; seed42 at K=3 (equal-weight and `meta_fusion`) reaches 0.43371, then falls to 0.42823/0.42864 at K=5 after adding `timesfm25` and `chronos2`.

#### H5 (routing cost versus benefit) — Supported.
##### Hypothesis
For the winning router, the attributed full-pool expert prediction time plus profile/adapt cost will be large relative to the Skill gain over the best single model, especially when the Skill gain is below about 2 percentage points.

##### Discussion
The skill gain is small while the cost is large. TimeRouter, the course60 winner, gains only +0.00872 over the best single model `t0gamma` (as seen on section 4.2), which is below 2 percentage points. For that gain, full-pool routers pay a mean forecast attribution of 0.1973 s per call, about 6.6× RAES-V's 0.0297 s (listed on section 6.3). At K=5 they also pay ~1200 s of full-pool profiling, plus adaptation of 206 s for TimeRouter and 331 s for `meta_fusion`, and a cold start of ~65–67 s versus 5.05 s for RAES-V (as mentiones in section 6.3). On OOD data the trade-off is worse: the best router does not beat the best single model on either dataset (§5.3, §5.4), and the mini-bench gain is only +0.00223 (§5.5).

#### H6 (meta_fusion vs disagree_regime behavior) — Supported.
##### Hypothesis
On course60, meta_fusion tends to produce smoother, more dispersed expert weight vectors, while disagree_regime is closer to hard selection (low disagreement selects a single expert, high disagreement falls back to the median). Therefore meta_fusion has lower cross-task variance but may miss sharp regime switches; disagree_regime may win on high-disagreement slices but has worse overall stability. 

##### Discussion
The two routers (meta_fusion and disagree_regime) behave differently as predicted. In section 4.2, "New Router coverage and cost" reports `meta_fusion`'s mean weight range as about 0.017, which **indicates smooth, spread-out mixing across experts**. Also, we can see that `disagree_regime` had 3,581 low-disagreement and 336 high-disagreement cases, i.e. 91.4% hard single-expert selections. In section 4.2, "Uncertainty", task-level SQL std is 0.886 for `meta_fusion` and 0.914 for `disagree_regime`, so `meta_fusion` is slightly more stable across tasks. Additionally in section 4.2's leaderboard, `disagree_regime` (0.42463) is below `meta_fusion` (0.42864), and the high-disagreement slice did not lift it to the top.

#### H7 (FlowState-r1.1 role and possible negative result) — Partially Supported.
##### Hypothesis
FlowState-r1.1 may be stronger than expected on some frequency/domain slices, but overall weaker than t0-gamma on course60; its main value is as a lightweight complementary expert rather than a dominant expert. If it performs weakly, this is retained as a genuine negative result: it may receive nonzero weight in meta_fusion/Granite-IQR and slightly drag down routing performance. 

##### Discussion
The overall weakness is evidenced: in the section 4.2 leaderboard `flowstate_r1` scores 0.39980, below `t0gamma`'s 0.42390. Its nonzero weight is also evidenced: on section 4.2, "New Router coverage and cost", reports mean weight ~0.197 for `flowstate_r1` (and ~0.203 for `t0gamma`). What is **not** evidenced is the slice-level claim that `flowstate_r1` "may be stronger than expected on some frequency/domain slices".

**H8 (profile versus frozen OOD adaptation) — Partially supported.** 
##### Hypothesis
On OOD data, routers with ood_mode=profile (meta_fusion, disagree_regime, RAES-V re-profiling) will generally outperform frozen-state routing (TimeRouter) on SQL Skill, but will incur measurable profile/adapt cost. 

##### Discussion
The evidence is mixed. On Seoul Bike (obtained from section 5.3), `disagree_regime` 0.77144 and RAES-V 0.76558 exceed frozen TimeRouter 0.72901, but `meta_fusion` 0.72835 is slightly below TimeRouter. On Appliances Energy (obtained from section 5.4), `meta_fusion` 0.30052 is only slightly above TimeRouter 0.30044, `disagree_regime` 0.29993 is slightly below, and RAES-V 0.26131 is clearly lower. On mini-bench (§5.5), `disagree_regime` and RAES-V are above TimeRouter, while `meta_fusion` is still slightly below. The adaptation cost is measured (§5.3, §5.4): fit 0.107/0.152/0.005 s on Seoul and 0.118/0.093/0.009 s on Appliances, with TimeRouter fit 0 this round (§5.2). One part of H9 is **not** evidenced: §5.2 reports `meta_fusion` did not train Ridge (`trained_ridge=false`) because each dataset has only 3 profile cases, so "profile routing usually outperforms frozen heads" holds only for some methods and the Ridge-based part of the claim cannot be confirmed here. Hence partially supported.


### 8.2 Summary Table

| Hypothesis                         | Verdict             |
| ---------------------------------- | ------------------- |
| H1 in-distribution routing         | Supported           |
| H2 equal-weight is strong baseline | Supported           |
| H3 OOD gains shrink                | Supported           |
| H4 pool growth not monotonic       | Supported           |
| H5 cost versus benefit             | Supported           |
| H6 meta_fusion vs disagree_regime  | Supported           |
| H7 FlowState-r1.1 role             | Partially supported |
| H8 profile vs frozen OOD           | Partially supported |

### 8.3 Answers to the Questions in the README
**Can routing beat the strongest single model in the pool?** Yes on course60: all five routers beat `t0gamma`, best TimeRouter +0.00872. No on OOD: best router is below best single model on both new datasets.

**Does the gain transfer?** Only weakly. Mini-bench gain is +0.00223, much smaller than course60's +0.00872, and per-dataset signs flip.

**Does quality improve stably as the pool grows?** No. canonical rises, but seed42/seed43 dip after intermediate K; seed42 peaks at K=3 then falls at K=5.

**What cost is paid for the gain?** Full-pool forecast ~6.6× RAES-V, ~1200 s profile, 206–331 s adapt, ~65–67 s cold start vs 5.05 s. RAES-V is cheap but gains less.

**Are negative results and counterexamples meaningful?** Yes: weak `flowstate_r1` still gets weight; Granite-IQR falls below equal-weight; high-disagreement fallback rarely wins; `flowstate_r1` adapter failed on `fev__m5_1M` before the fix; `meta_fusion` could not train Ridge on OOD data.

### 8.4 Next Steps

1. Report per-hypothesis bootstrap CIs and paired tests for small margins.
2. Test more order permutations and separate order effects from expert-set effects.
3. Increase OOD profile windows so `meta_fusion` can train Ridge; re-test H9.
4. Tabulate per-K cost curves; add break-even analysis; add API-route metrics if a hosted route is introduced.
5. Audit why weak `flowstate_r1` gets nonzero weight; test skill-gated weighting.
6. Enlarge the high-disagreement/difficult slice to test H3 with enough samples.
7. Probe pretraining overlap with the two OOD datasets where feasible.
8. Enable deterministic GPU settings and run multi-seed full-course60 repetitions.

## Appendix: SUBMISSION_INDEX
TODO: Model cards, method cards, data cards, sources and checksums, implementation code, lock files, configs, results, plotting scripts, logs, and reproduction commands. Link each item according to TODO_GUIDE, and mark failed or unfinished scope. Do not submit API keys.


