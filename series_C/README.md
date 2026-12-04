# Series C — Complex JSPSF Instances (129 Instances)

本目录收录 **C 复杂系列（129 个算例，`JSPSF2-C001`～`JSPSF2-C129`）**，算例名以 `_SF2C` 为后缀（如 `abz5_SF2C`）。

## 概要

- **算例数**：129（覆盖 `abz`、`ft10`、`la16`～`la25`、`la36`～`la40`、`orb1`～`orb10`（不含 `orb7`）、`swv1`～`swv15`、`ta1`～`ta80`、`yn1`～`yn4`；剔除 `ft6`、`ft20`、`la1`～`la15`、`la26`～`la35`、`swv16`～`swv20`）
- **规模范围**：100～2000 道工序（10×10 至 100×20）
- **柔性设置**：目标无序比按规模与形状分档（0.20～0.60），工件间允许 ±0.20 波动
- **上下界与最优性状态**：见 [`bounds_C.csv`](bounds_C.csv)
  - **已证明最优（`optimal`）**：**108 例**
  - **未证明（`open`）**：**21 例**（表中列出当前最强有效下界与最好可行解）
  - **方法来源**：解析下界（`Analytical LB`）、混合整数线性规划（`MILP`）与启发式算法（`Heuristic`）；全部上界均经独立可行性核验。不含约束规划（CP）等其他求解器的结果，口径说明见根目录 README 的“下界与最优性状态说明”

## 文件清单

| 路径 | 说明 | 数量 |
|---|---|---:|
| [`bounds_C.csv`](bounds_C.csv) | 129 例的下界、当前最好解、`optimal`/`open` 状态及方法来源 | 1 |
| `data/canonical/` | 统一 JSON 格式 | 129 |
| `data/dat/` | OPL DAT 格式 | 129 |
| `data/txt/` | 通用 TXT 格式 | 129 |
| [`metadata/instances_C.csv`](metadata/instances_C.csv) | 算例索引与柔性/指纹指标 | 1 |
| [`metadata/generation_manifest_C.csv`](metadata/generation_manifest_C.csv) | 逐例生成参数与确定性种子 | 1 |
| [`metadata/files_C.csv`](metadata/files_C.csv) | 387 个数据文件的 SHA-256 校验清单 | 1 |

完整说明见仓库根目录 [`README.md`](../README.md) 与 [`NOTICE.md`](../NOTICE.md)。
