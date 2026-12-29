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

## 2. Benchmarks and Experimental Setup

### 2.1 course60 Composition and Splits
**Sources and quotas:** 60 tasks = 20 GIFT-Eval + 20 FEV + 20 TIME; each task is one family. Task list fingerprint `4735151163762edcff2a508ba079a73d69bc14132e35797d221d6c0ad2784819`, prepared data fingerprint `ecd1ab77b806000449ba28cca40ea316755901a522748d214861983d8f10ecb7` (`configs/course60.json`, `reports/data_preparation.json`).

**Frequency groups:** `subhour`, `hour`, `day`, `week`, `month_plus`, 12 tasks each.

**Domains:** energy 9, nature 9, mobility 8, cloud 8, health 8, retail 8, economics 8, industry 2.

**Source × frequency group:**

| Source | subhour | hour | day | week | month_plus |
|---|---:|---:|---:|---:|---:|
| GIFT | 4 | 4 | 4 | 6 | 2 |
| FEV | 0 | 4 | 4 | 4 | 8 |
| TIME | 8 | 4 | 4 | 2 | 2 |

**Forecast steps (official test steps):** min 3, max 288, median 15.

**Entities and series:** 1,669 entities, 2,219 target series, 10,136 cases (1,669 CV + 4,550 profile + 3,917 test). Each task has at most 64 target series; multivariate entities are kept intact; 24 tasks reach the 64-series cap. 29 tasks have more raw entities than the cap. 21 tasks are single-entity, 21 have 64 entities; 26 tasks are multi-target. Entity selection uses `sha256("42:{family}:{id}")`.

**History and context:** full history length min 3, max 52,392; model context written to `inputs/*.npz` is `min(cutoff, 1024)`, min 3, max 1024; 30 tasks have at least one case reaching the 1024 cap.

**Splits and protocol:** "test window 3" means **at most 3 official test origins**, with each origin still forecasting the official `horizon` steps. Actual test origins: 1,027 entities with 3, 194 with 2, 448 with 1. Profile/CV lie strictly before the first test origin: try `first_test - 4h/-3h/-2h/-1h`, the first valid origin is CV, the rest are profile (at most 1 CV + 3 profile); when fewer than 2 history windows are available, only `profile_horizon` is shortened, and the official test horizon is unchanged. Each selected entity has exactly 1 CV case; profile window counts are 3 (1,419 entities), 2 (43), 1 (207). Tasks with shortened profile horizon: `fev__australian_tourism`, `fev__ercot_1M`, `fev__m5_1M`, `fev__restaurant`, `fev__world_tourism`. All 60 tasks and all experts use the same prepared split. TimeRouter's additional 5-fold GroupKFold is for router training, not data splitting.

### 2.2 Targets and Covariates

**Targets:** each task has a fixed target list. Univariate tasks use one target column; multivariate tasks forecast all targets jointly as channels of the same entity, scored per target and then averaged within the case. The 64 cap counts target series. There are 26 multi-target tasks, e.g., `fev__boomlet_1855` (52), `fev__jena_weather_D` (21), `gift__ett1_W` (7), `gift__bizitobs_l2c_5T` (7), etc.

**Covariates:** after preparation, 18/60 tasks have covariates (per `prepared/course60/index.json` → `covariate_names`; the `covariate_count` field in `configs/course60.json` is incomplete). Experiments do not automatically add calendar/holiday features; known-future comes only from data source declarations.

- **Known-future:** `fev__epf_be` (generation/load forecast), `fev__favorita_stores_1W` (onpromotion), `fev__m5_1M` (sell_price, event_*, snap_*), `fev__rohlik_sales_1D` (orders, price, discount, holidays, etc.), `fev__rossmann_1W` (Open, SchoolHoliday, StateHoliday, Promo), `fev__solar_with_weather_1H` (wind speed, sunshine, humidity, rainfall, snowfall, temperature, pressure).
- **Observed-past:** FEV's favorita `oil_price`, fred 4 macro series, gvar `poil/pmat/pmetal`, kdd 9 turbine sensors, rohlik `availability`, rossmann `Customers`, solar irradiance/cloud cover, uk_covid 5 vaccine/hospitalization fields; GIFT `past_feat_dynamic_real_*` (M_DENSE 7, bitbrains_fast 5, bitbrains_rnd 5, bizitobs_application 35, bizitobs_l2c 2, bizitobs_service 34).
- **Static:** favorita, m5, redset, restaurant, rohlik, rossmann.
- **TIME tasks:** no covariates in prepared cases.

**How each expert consumes them:**

| Expert | Past | Known-future | Static | Notes |
|---|---|---|---|---|
| chronos2 | Yes | Yes | Unused | `cross_learning=False` |
| timesfm25 | Unused | Yes (XReg) | Yes (XReg) | Past-only dropped; missing static omitted only within XReg |
| timestral | Yes | Yes | Unused | Numeric and categorical covariates |
| t0gamma | Yes (extra context variables) | Yes (`future_covariates`) | Unused | Static unused |
| flowstate_r1 | Unused | Unused | Unused | Univariate; each target channel forecast separately |

**Preprocessing:** prepare saves raw context (including NaN). The MASE/SQL scale is the mean absolute seasonal difference over history before the cutoff. Categorical covariates are encoded with a history vocabulary; unseen values are `-1`. `clean_history` does forward fill and first-value fill, used for TimesFM input, FlowState all-missing fallback, and t0 empty target rows. FlowState additionally trims leading NaNs per channel. The experiment wrapper does no global target scaling; TimesFM internally sets `normalize_inputs=True`. After inference, each expert's 9 quantiles are sorted (rearrangement); this step uses no labels. Missing labels are masked at scoring time, not imputed. TimesFM takes the XReg path on 2,180/10,136 course60 cases; 215 cases omit at least one missing static field.

### 2.3 Metric Definitions

**Primary ranking metric: SQL Skill**, higher is better; SeasonalNaive has SQL Skill 0.

**SQL:** quantiles \(q_{0.1},\ldots,q_{0.9}\); pinball loss \(2\max(\tau(y-q),(\tau-1)(y-q))\); SQL = average over the 9 quantiles and horizon steps, then divided by the historical seasonal scale. The point forecast is the 0.5 quantile. The scale is the mean absolute seasonal difference over legitimate history, with seasonality from the task/GluonTS convention.

**SeasonalNaive** is computed with local StatsForecast `SeasonalNaive`, using residual intervals 20/40/60/80; officially stored leaderboard scores are not used.

**SQL Skill:** for the SQL values of the 60 tasks,
\[
\mathrm{SQL\_Skill}=1-\exp\bigl(\mathrm{mean}(\log(\mathrm{clip}(\mathrm{SQL}/\mathrm{SQL}_{\mathrm{SeasonalNaive}},0.01,100)))\bigr)
\]
When both errors are 0 the ratio is 1; otherwise the denominator floor is \(10^{-12}\). Task SQL is the average over that task's test cases; tasks are equally weighted. MASE Skill uses the same formula.

**Also reported:** MASE, median MAE/RMSE, sMAPE, WQL, `CRPS_proxy` (= WQL, a discrete 9-quantile proxy, not exact CRPS), ND, Win Rate (ties 0.5, depends on the method set), 95% CI (1,000 family-clustered paired bootstraps, seed 42).

**Grouped metrics** (`grouped_metrics.csv`): dimensions are `source`, `domain`, `frequency_group`; each group reports that group's tasks' SQL Skill relative to SeasonalNaive; there is no horizon grouping and no step-wise metric table.

**Coverage:** in this experiment it means evaluation completeness, not 80% interval coverage. Method coverage = all 60 tasks / 3,917 test cases present; label coverage = `valid_targets` (scale available) and `valid_points` (finite labels). On the five-expert test set all methods share the same mask: 5,450/5,477 target series valid; 25 test cases have `valid_targets < total_targets` (`fev__favorita_stores_1W`, `fev__redset_1H`, `gift__bitbrains_fast_storage_H`, `gift__car_parts_with_missing`, `gift__covid_deaths`, `gift__temperature_rain_with_missing`); 11 test cases have `valid_points = 0`.

### 2.4 Hardware and Environment

Measured hardware: Windows 11 10.0.26300; Intel Core Ultra 5 235; NVIDIA GeForce RTX 4060 8188 MiB; RAM about 15.38 GB. All five experts run with `device: cuda`, and all 10,136 prediction JSONs per expert have `peak_gpu_bytes > 0`; course60 expert runs have no full-machine CPU fallback. Some paths still use CPU: TimesFM XReg `force_on_cpu=True`, worker `JAX_PLATFORMS=cpu`, router on CPU; these paths still retain GPU memory allocation. Peak memory: Chronos-2 about 0.49–0.63 GB, TimesFM about 1.03–1.05 GB, Timestral about 0.85–2.02 GB, t0 about 1.04–1.14 GB, FlowState about 0.09–0.15 GB.

Environment: Python 3.11.18; torch 2.10.0+cu128; three isolated environments core / models / t0. Lock files: `envs/core.lock.txt`, `envs/models.lock.txt`, `envs/t0.lock.txt`; torch separately in `envs/torch.txt`.

| Expert | Environment | Library identity | Weight revision |
|---|---|---|---|
| chronos2 | models | `third_party/chronos`, `chronos-forecasting 2.3.3.dev0`, commit `1224fafa91e1ecd6674f5204066b159e40b5e4a1` | `29ec3766d36d6f73f0696f85560a422f50e8498c` |
| timesfm25 | models | `third_party/timesfm 3.0.2`, commit `918df02c9d366b2145bc5876135fa2131d3ed2a6` | `1d952420fba87f3c6dee4f240de0f1a0fbc790e3` |
| timestral | models | `third_party/timestral 1.0.0`, commit `a534bdbd244d64f3d9d743f46c7bf6fc330ed4ff` | `9874d252ab0aae16f7f7c999f98f98d6ad7d8365` |
| t0gamma | t0 | PyPI `tfc-t0==0.6.1` | `fef67abad3eed4f227c7b536a6e8ee4e9ab1080d` |
| flowstate_r1 | models | `third_party/granite` commit `ca04f022484d34d64c29859f7b5c65668fd62558` | r1.1 `b80e0f1b1c2d90edebe3d4f243ad046a3f935daa` |

### 2.5 Random Seeds

The course seed is 42 in `configs/protocol.yaml`. Locations: entity sampling `sha256("42:{family}:{id}")` (`data.py`); expert worker `torch.manual_seed(42)`, `np.random.seed(42)` (`worker.py`); bootstrap CI `np.random.default_rng(42)` (`experiment.py`); TimeRouter OOF seed 42, final heads seeds 42–46; grow addition orders are `canonical` plus two permutations from `default_rng(42)` and `default_rng(43)`.

No multi-seed repetition of full course60 predictions was done; extra seeds are used only for TimeRouter's 5 heads and the two grow orders. Expert inference requests native quantiles, with no experiment-level Monte Carlo sampling. Workers do not set `cudnn.deterministic` or `CUBLAS_WORKSPACE_CONFIG`; GPU runs are seeded but not guaranteed bitwise identical across machines. SeasonalNaive residual intervals are deterministic given the history. `meta_fusion` Ridge and `disagree_regime` use no extra seeds.

### 2.6 Caching and Cost Accounting

**Cache contents:** expert predictions `D:\TSRouteLab_intento3\predictions\{benchmark}\{model}\{case_id}.npz/.json`; SeasonalNaive predictions in the same tree; router states under each run directory (`timerouter.json`, `raes_v.json`, `plugins/*/state.json`); in-process LRU of predictions already loaded during routing. Profiles are stored as ordinary CV/profile prediction cases and reused.

**Cache key** (`worker.py`): SHA256 of prepared data fingerprint, `models.lock.json` entry, worker/code hash, model spec, adapter hash, runtime identity (source commit + environment lock SHA256 + torch), and device. A mismatch raises an error rather than silently reusing.

**Location and sharing:** the cache is under ResourceRoot and shared by subsequent `reproduce`/`grow`/`ood` runs on that root; it is not shared with `D:\TSRouteLab_student`.

**Cost attribution:** `forecast_attributed_s` = sum of raw `amortized_forecast_seconds` for `required_models`; cache hits reuse the original measured time and are not recorded as 0. `route_measured_s` counts only the router call; expert NPZs are loaded before timing, so route time excludes expert cache I/O. Plugin routers, Granite-IQR, TimeRouter, and equal-weight have `required_models` = full pool; RAES-V has only the selected single expert, so its attributed forecast cost is one expert. Cold-start latency (`latency.py`) forbids prediction cache hits and measures real load + inference. `costs.csv` records `prediction_source = "cached expert outputs; forecast attribution from original measured batches"`. H6 uses this accounting, with no dollar pricing.

### 2.7 Versions, Fingerprints, and Commands

**Data fingerprints:** course60 task list `4735151163762edcff2a508ba079a73d69bc14132e35797d221d6c0ad2784819`; prepared data `ecd1ab77b806000449ba28cca40ea316755901a522748d214861983d8f10ecb7`; GIFT data revision `30841734ac5cfddbd0c3bad6d09d2b6b32becbb0`; source commits in `configs/sources.lock.json`.

**Weight SHA256 (`configs/models.lock.json`):**

| Expert | model.safetensors SHA256 |
|---|---|
| chronos2 | `ddcda3c7508bf2528087723e98a20707cc04b7f370ae275a9fd88078ddba4f42` |
| timesfm25 | `2f776efe6245e42b24bc4153ffdf61810140210e4bd3b01fb21f7aa779ab6ce8` |
| timestral | `1456effb9927e3daa8c7234f10497e3424233869245a9c72b8ecebaf7ad2b7fa` |
| t0gamma | `1603e255629be22ea45518b502f16c55d06821c7090a1a851673e779e9c245a6` |
| flowstate_r1 | `a4a745458cfef1cce84ef060a2e7fe515e40a2e5b0ea54fb079570a75f324862` |

**Prediction cache keys (`predictions/course60/*/run.json`):** chronos2 `cfe5f8c3704d6077ae2da75022281e4bf80dba0d267431f1c86bd8d59956b090`; timesfm25 `ea4f1006cdde486dce2e04dd4d85fae1b1a4221813858052a2e6766add7ccd2f`; timestral `3399bb2fa18af35011920479fad881bf20e851f9ae291d059a09a8c6dc84477e`; t0gamma `a7db92f6d4e61615ec72e4ab3d7b1a0aca7aba76b801abab32e730acdaad647e`; flowstate_r1 `71158a78495fb2cf53254cd1199c9c5e53478147ca84a99e25008b2f60f6a72f`; SeasonalNaive `f803d580d04192232f3a84a57df85179e1c11de217805b7e862a020dac68d652`.

**Environment locks and worker hash:** models lock `949bf11f280ef1e1ea960f4c9e3104e519f2f2c0c5189b7f3a2de75399d02643`; t0 lock `50900d41a2f1f0ef67115372df155ffa8d3fea23a3135a873bc9610df5618e5b`; worker `ff473230f173c23b13d18e5d1978a62d5d9302d6079647235b90034a3abfb6c7`.

**Five-expert router artifacts** (`runs/course60/reproduce/67a01f21ae09`): `timerouter.json` `7038722bdc9f341f46269071fda36e2bcaa296fe18cabb2fe9355709a7d0b2b2` (this hash is later reused as the frozen OOD head); `raes_v.json` `aa26138de3df2a87f15a9d3f1fab6f2e72438feddd93f66f48e6085e14d54ae1`; `training_stamp.json` key `e09f610b3fce863311a394b152e085934634dc2add0fde1ba997f591b1317d96`; plugin identities meta_fusion `14e8ae88157e9ed704a7bc4d72df8dd5ddd33933dda64e9510bd2642c9f0e9a1`, disagree_regime `9badbed823a89e40fb55ff9b521285203dd9f60f747d76ee229e6586712e3673`. The three-expert example TimeRouter hash differs: `bf962cbdfb10726c69576b7b3a9989d5768d2fc535977365c7ad5a4e1382f9cb`.

**ResourceRoot:** `D:\TSRouteLab_intento3`. The form had selected `D:\TSRouteLab_student`, but that directory was occupied by another copy, so an independent path was used.

**Commands executed:**

- `.\lab.ps1 setup -ResourceRoot D:\TSRouteLab_intento3`, exit code 0
- setup again to create the `t0` environment, exit code 0
- `.\lab.ps1 fetch`, exit code 0
- `.\lab.ps1 prepare`, exit code 0
- `.\lab.ps1 doctor`, exit code 0
- `.\lab.ps1 verify`, 20 passed, exit code 0
- `scripts/verify_resources.py --root D:\TSRouteLab_intento3`, PASS, 160 items
- `.\lab.ps1 smoke`, first failed on FlowState import (exit code 1); after the fix, reran 70 cases / 5 experts, exit code 0
- Three-expert reproduce: `scripts/run_recorded.py --root D:\TSRouteLab_intento3 reproduce --models chronos2 timesfm25 timestral`, exit code 0, wall clock 2192.07 s, recorded in `acceptance/20261228T100408Z_reproduce.json`, result `runs/course60/reproduce/de372bb3210c`
- Five-expert reproduce (successful rerun): same command plus `t0gamma flowstate_r1`, result `runs/course60/reproduce/67a01f21ae09`, recorded in `acceptance/20261228T112058Z_reproduce.json`

The pool of the three-expert run is not the five-expert pool assumed in Chapter 1 and serves only as an example baseline; five-expert expanded-pool results are in Chapter 4. The ood / mini-bench / grow / latency commands are in `report/work_log.md`, reusing this protocol and ResourceRoot; those commands belong to Chapters 5–6.
