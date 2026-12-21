# synthmdata-Scada — 工艺参数数据合成工具

独立仓库，承载工艺参数类数据合成工具（与 `synthmdata-VIB` 的振动/声纹合成工具同构）。

## 工具

- `scada_sim/` — SCADA 时序机理仿真（氧化风机首模板：三态状态机 + 工况信号层 + 故障注入层）
  五步流程：①规则注入→②标定+生成→③后验真调 noisecheck→④标志评分→⑤归档三件套。
  noisecheck 侧经 `csv_scada` 委托通道校验（DCS CSV 格式 + 5 项检查）；
  归档为 CSV + Parquet + schema.json 三件套，并附可视化评估包（3 图 + 统计卡）。
- `gen_bt_sim/` — 风电发电机轴承温度（GEN-BT）工艺参数合成（单机组：功率主 + 轴承温度副）
  五步流程同前；noisecheck 侧走声明式 `channel_layout` 布局（`csv_scada@wind_gen_bt_csv`：
  冻结/量程/野值/运行域残差漂移 4 项），产物为 UTF-8 BOM CSV + Parquet + schema.json。

## 评估原料层（维度③ 训练可用性）

- `modal_features.py` — 模态统计特征层（SCADA 27 维 / GEN-BT 11 维）、kNN Coverage/Density、模式坍缩判定
- `modal_eval.py` — 判别不可分性（按行分组 k-fold + 阴阳对照）、`ai_detect_rate` / `training_usability` 回填
- `compat.py` — 历史 run.json 兼容归一（schema 1.0 → 1.1）
- `batch.py` — 跨任务批次聚合清单 `batch_manifest.json`
- `categories.yaml` — 类别/工况台账（`scada.oxidation_fan` / `wind.gen_bt`）

## 依赖约定（重要）

本仓库必须与 `FDL-engine`、`noisecheck` 保持平级目录关系：后验校验通过 subprocess 平级调用
noisecheck，FDL 解析复用 FDL-engine 的 `app.fdl`（`sys.path` 注入，无 pip 安装）。

```
AIReady/
├── FDL-engine/            # FDL 解析器（sys.path 注入目标）
├── noisecheck/            # 后验校验（subprocess 平级调用）
└── synthmdata-Scada/      # 本仓库
```

`app` 是 FDL-engine 与 noisecheck 共用的顶层包名。后验子进程需要 PYTHONPATH 含 noisecheck，
此时 `import app` 会命中 noisecheck/app（无 fdl 子包），因此 `gen_bt_sim.archive._fdl_modules()`
在导入前把 FDL-engine 提到 sys.path 最前，并清掉已解析到其它仓库的 `app*`。

## 运行

```powershell
cd synthmdata-Scada
.venv\Scripts\python.exe -m scada_sim run --task tasks\scada_oxidation_fan_demo.yaml
.venv\Scripts\python.exe -m scada_sim run --task tasks\scada_oxidation_fan_normal.yaml
```

SCADA 时序仿真（氧化风机；演示组 `scada_oxidation_fan_{demo,surge,sensor_spike,normal}`）。

GEN-BT 轴承温度（风电，标定源 `sample_real_out/wind_gen_bt_004.parquet`）：

```powershell
.venv\Scripts\python.exe -m gen_bt_sim run --task tasks\gen_bt_004_normal.yaml
.venv\Scripts\python.exe -m gen_bt_sim run --task tasks\gen_bt_004_bearing_drift.yaml
```

产物落 `synthetic/<task_id>/`：Parquet + `descriptors/<EVT_ID>.json`（`generated_data_indicator=1`）
+ `audit/<task_id>.run.json`（Switch10 六项字段）。scada_sim 额外落
`audit/validation/`（GBK CSV 副本 + noisecheck 报告）与 `audit/evals/`（eval 图×3 + stats_card.md）。

## 测试

```powershell
.venv\Scripts\python.exe -m pytest tests\scada_sim -q
.venv\Scripts\python.exe -m pytest tests\gen_bt_sim -q
.venv\Scripts\python.exe -m pytest tests\test_modal_p2_real.py tests\test_usability_p2.py -q
```
