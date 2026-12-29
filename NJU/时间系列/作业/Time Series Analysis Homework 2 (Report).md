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
下面九条假设在看到正式 course60、新数据和扩池结果之前写下，作为第 4–6、8 章的对照依据。

**H1（分布内路由）**
在 course60 上，五个路由方法（RAES-V、Granite-IQR、TimeRouter、meta_fusion、disagree_regime）中至少有一个会在总体 SQL Skill 上超过五专家池中的最佳单模型（预计可能是 t0-gamma）。

**H2（等权是强对照）**
在 course60 上，至少一个学习型组合路由（meta_fusion、Granite-IQR 或 TimeRouter）会超过等权集成，但差距较小。

**H3（分歧信号与误差/不确定性信号不同）**
disagree_regime 不会简单模仿 RAES-V 或 Granite-IQR，其决策模式会与二者不同；特别是在困难任务上，高分歧回退（专家中位数）有时会超过最佳单专家，而低分歧时的单专家选择有时会输给简单平均。

**H4（OOD 收益收缩）**
在 Seoul Bike 和 Appliances Energy 上，最佳路由与最佳单 TSFM 的差距会比 course60 更小，甚至可能变号。具体而言，ood_mode=profile 的 meta_fusion 和 disagree_regime 适应得比冻结状态的 TimeRouter 类路由更好，但仍不如在 course60 上可靠。

**H5（扩池不单调）**
在 K=2/3/4/5 及三种加入顺序下，路由的 SQL Skill 不会在所有情况下严格递增。加入弱专家或冗余专家（例如只在窄状态下强的专家）可能使某些路由的 skill 下降或不变。

**H6（路由成本与收益）**
对获胜路由而言，归因的全池专家预测时间加上 profile/adapt 成本，相对于最佳单模型的 Skill 增益会很大，尤其是当 Skill 增益低于约 2 个百分点时。这是一个定性成本收益判断，不是美元价格。

**H7（meta_fusion 与 disagree_regime 行为差异）**
在 course60 上，meta_fusion 倾向于产生更平滑、更分散的专家权重向量，而 disagree_regime 更接近硬选择（低分歧选单专家，高分歧回退到中位数）。因此 meta_fusion 跨任务方差更低，但可能错过剧烈状态切换；disagree_regime 可能在高分歧切片上获胜，但整体稳定性较差。

**H8（FlowState-r1.1 的角色与潜在负结果）**
FlowState-r1.1 在某些频率/领域切片上可能比预期更强，但在 course60 总体上弱于 t0-gamma；其主要价值是作为轻量互补专家而非主导专家。如果它表现较弱，则作为真实负结果保留：它可能在 meta_fusion/Granite-IQR 中获得非零权重并略微拖累路由表现。

**H9（profile 与冻结 OOD 适配）**
在 OOD 数据上，ood_mode=profile 的路由（meta_fusion、disagree_regime、RAES-V 重画像）在 SQL Skill 上通常会优于冻结状态路由（TimeRouter），但会产生可测量的 profile/adapt 成本。




## 3. New TSFMs and New Routers
TODO: Introduce at least two new families of TSFMs respectively, giving source, model name, license, version, inputs/outputs, requirements, and adaptation differences.
TODO: Declare the standard route or the LLM/API route, explain the mechanism, source, common-pool adaptation, and state updates of each newly added method one by one; for the API route, explain where the LLM/service actually participates, the prompts, and the request budget. Attach model cards and method cards.

## 4. course60 Results
TODO: Present complete results for the examples and the final expanded pool separately, listing coverage, grouped metrics, and cost for each new TSFM and new Router. Compare the strongest single model in the pool, equal-weight ensemble, and routing; discuss uncertainty, counterexamples, and failures.

## 5. New-Data Mini-Bench Beyond the Three Leaderboards
TODO: Original sources of at least two datasets, table of exclusions from each of the three leaderboards, obvious differences from the tasks most similar to course60, loaders and splits.
TODO: All method results for each dataset and the summary, frozen/reprofiled conditions, transfer gains and adaptation costs; clearly state where pretraining overlap cannot be confirmed.

## 6. Model Pool Growth and Serving Cost
TODO: Include three orders of adding new experts and K=2/3/4/5; effectiveness and cost curves for all methods.
TODO: insert/profile/adapt/route/forecast, real cold start, same set in different orders, caching effects; for the API route add call volume, token/billing volume, fees, failure retries, and fallback.

## 7. AI Collaboration and Personal Contribution
TODO: Representative prompts, adopted/rejected suggestions and how they were verified, your own model selection, hypotheses, controls, troubleshooting, and improvements. Do not present Agent suggestions as thinking you independently completed.

## 8. Conclusions, Limitations, and Next Steps
TODO: Answer the initial hypotheses item by item, distinguishing evidence-supported from unknown. Give follow-up validation plans derived from the experimental results.

## Appendix: SUBMISSION_INDEX
TODO: Model cards, method cards, data cards, sources and checksums, implementation code, lock files, configs, results, plotting scripts, logs, and reproduction commands. Link each item according to TODO_GUIDE, and mark failed or unfinished scope. Do not submit API keys.

---


## 1. Background, Problems, and Hypotheses
### 1.1 Conceptual Definitions
**TSFM (Time Series Foundation Model).** A TSFM is a model pretrained on large-scale time series corpora that can forecast unseen series without task-specific training. This project uses TSFMs as zero-shot experts: weights are not updated, and each model maps a given history (and available covariates) to nine quantiles from 0.1 to 0.9. Different TSFMs differ in supported frequencies, forecast lengths, covariate handling, and inference speed, so multiple experts are placed into the same model pool.
  
**Zero-shot.** Zero-shot means the model forecasts series it has not been explicitly trained on, using only the given context, without fine-tuning. All TSFM experts in this project run in zero-shot mode; the only allowed adaptation is Router-side profile/adapt on legitimate history, not updating expert weights.
  
**Routing.** Routing is the process in which the Router inspects task-level signals (e.g., profile SQL, historical validation error, interval width, or inter-expert disagreement) and decides how to select or combine experts in the pool. 
  
**Generalization.** Generalization here refers to whether routing gains obtained on course60 can transfer to new data with different distributions (Seoul Bike and Appliances Energy), and whether they hold under both frozen and re-profiled Router states; it also includes whether pool expansion generalizes under different addition orders and pool sizes.
  
### 1.2 Testable Expectations Before Experiments
The following nine hypotheses were written down before seeing the formal course60, new-data, and pool-expansion results, as the basis for comparison in Chapters 4–6 and 8.
  
**H1 (in-distribution routing)**
On course60, at least one of the five routing methods (RAES-V, Granite-IQR, TimeRouter, meta_fusion, disagree_regime) will exceed the best single model in the five-expert pool (expected to possibly be t0-gamma) on overall SQL Skill. 
  
**H2 (equal-weight is a strong baseline)**
On course60, at least one learned combination router (meta_fusion, Granite-IQR, or TimeRouter) will exceed the equal-weight ensemble, but the gap will be small.
  
**H3 (disagreement differs from error/uncertainty signals)**
disagree_regime will not simply mimic RAES-V or Granite-IQR, and its decision pattern will differ from both; in particular, on difficult tasks, high-disagreement fallback (expert median) will sometimes exceed the best single expert, while low-disagreement single-expert selection will sometimes lose to simple averaging. 
  
**H4 (OOD gains shrink)**
On Seoul Bike and Appliances Energy, the gap between the best router and the best single TSFM will be smaller than on course60, and may even change sign. Specifically, meta_fusion and disagree_regime with ood_mode=profile will adapt better than frozen TimeRouter-style routers, but still less reliably than on course60. 
  
**H5 (pool growth is not monotonic)**
At K=2/3/4/5 and under three addition orders, routing SQL Skill will not strictly increase in all cases. Adding weak or redundant experts (e.g., experts strong only in narrow regimes) may cause some routers' skill to decrease or stay unchanged.
  
**H6 (routing cost versus benefit)**
For the winning router, the attributed full-pool expert prediction time plus profile/adapt cost will be large relative to the Skill gain over the best single model, especially when the Skill gain is below about 2 percentage points. This is a qualitative cost-benefit judgment, not a dollar price. 
  
**H7 (behavioral difference between meta_fusion and disagree_regime)**
On course60, meta_fusion tends to produce smoother, more dispersed expert weight vectors, while disagree_regime is closer to hard selection (low disagreement selects a single expert, high disagreement falls back to the median). Therefore meta_fusion has lower cross-task variance but may miss sharp regime switches; disagree_regime may win on high-disagreement slices but has worse overall stability. 
  
**H8 (role of FlowState-r1.1 and possible negative result)**
FlowState-r1.1 may be stronger than expected on some frequency/domain slices, but overall weaker than t0-gamma on course60; its main value is as a lightweight complementary expert rather than a dominant expert. If it performs weakly, this is retained as a genuine negative result: it may receive nonzero weight in meta_fusion/Granite-IQR and slightly drag down routing performance. 
  
**H9 (profile versus frozen OOD adaptation)**
On OOD data, routers with ood_mode=profile (meta_fusion, disagree_regime, RAES-V re-profiling) will generally outperform frozen-state routing (TimeRouter) on SQL Skill, but will incur measurable profile/adapt cost. 

## 2. Benchmarks and Experimental Setup
TODO: course60 composition and splits, targets/covariates, metric definitions, hardware and environment, random seeds, caching and cost accounting. Attach versions, fingerprints, and commands.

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

**Cost attribution.** `forecast_attributed_s` = sum of raw `amortized_forecast_seconds` for `required_models`; cache hits reuse the original measured time and are **not** recorded as 0. `route_measured_s` counts only the router call; expert NPZs are loaded before timing, so route time excludes expert cache I/O. Plugin routers, Granite-IQR, TimeRouter, and equal-weight have `required_models` = full pool; RAES-V has only the selected expert, so its attributed forecast cost is one expert. Cold-start latency (`latency.py`) forbids cache hits and measures real load + inference. `costs.csv` records `prediction_source = "cached expert outputs; forecast attribution from original measured batches"`. H6 uses this accounting, with no dollar pricing. **Note:** monetary cost is omitted because no reliable price exists for this consumer-GPU setup; energy/time are the accounting units.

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



In a few sentences explain me this: 
1. In "course60 is a 60-task evaluation set", what does task mean?
2. In scale, what does entinty, case, profile and to cap.
3. In Split, where does Test window 3, comes from? What is CV?
4. Give me a better idea of the seeds subsection. Who and why chose 42? Why TimeRouter uses extra seeds?
5. In the hardware/environment subsection, what is the weight revision column? What is it used for? Do I really need to have it?


