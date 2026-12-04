# Series S — Standard JSPSF Instances (161 Instances)

本目录收录 **S 标准系列（161 个算例，`JSPSF2-S001`～`JSPSF2-S161`）**，算例名以 `_SF2` 为后缀（如 `abz5_SF2`）。

## 概要

- **算例数**：161（覆盖 JSPLIB 中的 `abz`、`ft`、`la`、`orb`（不含 `orb7`）、`swv`、`ta`、`yn` 全部 161 个正加工时间基础算例）
- **规模范围**：36～2000 道工序（6×6 至 100×20）
- **柔性设置**：目标无序比按规模与形状分档（0.20～0.50），各工件无序比控制在目标值 ±0.05 内
- **上下界与最优性状态**：见 [`bounds_S.csv`](bounds_S.csv)
  - **已证明最优（`optimal`）**：**111 例**（均由可行解达到有效解析下界 `Analytical LB` 严格认证最优）
  - **未证明（`open`）**：**50 例**（表中列出 `Analytical LB` 下界与当前最好可行解）
  - **方法来源**：解析下界（`Analytical LB`）与启发式算法（`Heuristic`）

## 文件清单

| 路径 | 说明 | 数量 |
|---|---|---:|
| [`bounds_S.csv`](bounds_S.csv) | 161 例的下界、当前最好解、`optimal`/`open` 状态及方法来源 | 1 |
| `data/canonical/` | 统一 JSON 格式 | 161 |
| `data/dat/` | OPL DAT 格式 | 161 |
| `data/txt/` | 通用 TXT 格式 | 161 |
| [`metadata/instances_S.csv`](metadata/instances_S.csv) | 算例索引与柔性/指纹指标 | 1 |
| [`metadata/generation_manifest_S.csv`](metadata/generation_manifest_S.csv) | 逐例生成参数与确定性种子 | 1 |
| [`metadata/files_S.csv`](metadata/files_S.csv) | 483 个数据文件的 SHA-256 校验清单 | 1 |

完整说明见仓库根目录 [`README.md`](../README.md) 与 [`NOTICE.md`](../NOTICE.md)。
