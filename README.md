# JSPSF-instances

**顺序柔性作业车间调度（JSPSF）算例库，按 S 标准系列与 C 复杂系列独立分目录发布，共 290 个算例。**

基础加工时间、指定机器与参考工艺顺序继承自 [JSPLIB](https://github.com/tamy0612/JSPLIB)（ABZ、FT、LA、ORB、SWV、TA、YN 七类，不含含零加工时间的 `orb07`）；全部 290 例的工艺先后关系（有向无环图 `FF`）均采用分段顺序柔性结构生成，柔性比例随算例规模与长宽比调节。

**仓库地址：<https://github.com/zy111-max/JSPSF-instances>**  
**固定版本：<https://github.com/zy111-max/JSPSF-instances/tree/v1.0.0>**

## 两个独立系列

| 系列 | 目录 | 算例数 | 命名示例 | 下界与当前最好解 | 已证最优（`optimal`） | 未证明（`open`） |
|---|---|---:|---|---|---:|---:|
| **C 复杂系列** | [`series_C/`](series_C/README.md) | 129 | `abz5_SF2C` | [`series_C/bounds_C.csv`](series_C/bounds_C.csv) | 108 | 21 |
| **S 标准系列** | [`series_S/`](series_S/README.md) | 161 | `abz5_SF2` | [`series_S/bounds_S.csv`](series_S/bounds_S.csv) | 111 | 50 |
| **合计** | — | **290** | — | — | **219** | **71** |

- **[`series_C/`](series_C/README.md)（复杂/困难系列，129 例）**：剔除易达机器负载界的矩形算例（`ft6`、`ft20`、`la1`～`la15`、`la26`～`la35`、`swv16`～`swv20`），扩大顺序决策空间并允许工件间无序比在目标值 ±0.20 内波动。上下界由解析下界（`Analytical LB`）、混合整数线性规划（`MILP`）与启发式算法（`Heuristic`）计算得到。
- **[`series_S/`](series_S/README.md)（标准系列，161 例）**：覆盖全部 161 个基础 JSPLIB 算例，各工件无序比控制在目标值 ±0.05 内。上下界由解析下界（`Analytical LB`）与启发式算法（`Heuristic`）计算得到。

## 下界与最优性状态说明

目标函数为最小化最大完成时间 $C_{\max}$。[`series_C/bounds_C.csv`](series_C/bounds_C.csv) 与 [`series_S/bounds_S.csv`](series_S/bounds_S.csv) 各自独立存放，均包含 9 列：`canonical_id、instance_name、series、operations、lower_bound、upper_bound、status、lb_method、ub_method`。

- **`status = optimal`**：最优性已严格证明（`lower_bound == upper_bound`），包括由可行解达到有效解析下界认证最优，或由 MILP 精确求解器证明最优。
- **`status = open`**：上述方法尚未证明最优；表中同时给出目前最强的有效下界 `lower_bound` 与当前最好可行解 `upper_bound`（不将上界称为最优值）。
- **`Analytical LB`**：基于固定先后关系的资源子集解析下界（与基于固定前驱/后继负载的 Jackson 抢占式单机下界等价），仅依赖输入数据，可在 0.5 秒内完成计算。
- **`MILP` / `Heuristic`**：`MILP` 表示混合整数线性规划模型求解得到的对偶下界或可行上界；`Heuristic` 表示启发式搜索算法得到的已校验可行上界。
- **计算口径**：表中的下界、上界与 `optimal`/`open` 状态只来自上述方法，不含约束规划（CP）等其他求解器的结果。因此，部分 `open` 算例可能已由其他方法得到更好的可行解或被证明最优；使用本算例库的文献若采用包含这类结果的参考值，其最好已知解和已证最优算例数可能与本表不同。

## 柔性设计规则

记 `ρ = 工件数 / 机器数`；**无序比**指同一工件内没有先后关系的工序对所占比例（0 为经典 JSP）。

| 形状 | 工序数 | 代表规模 | S 目标无序比（±0.05） | C 目标无序比（±0.20） |
|---|---:|---|---:|---:|
| ρ ≤ 1 | ≤ 100 | 6×6、10×10 | 0.40 | 0.40 |
| ρ ≤ 1 | 101～225 | 15×15 | 0.45 | 0.55 |
| ρ ≤ 1 | > 225 | 20×20 | 0.50 | 0.60 |
| 1 < ρ ≤ 1.4 | 300 | 20×15 | 0.35 | 0.45 |
| 1.4 < ρ < 2 | ≤ 225 | 15×10 | 0.20 | 0.20 |
| 1.4 < ρ < 2 | > 225 | 30×20 | 0.30 | 0.30 |
| ρ ≥ 2 | ≤ 300 | 10×5、15×5、20×5、20×10、30×10 | 0.40 | 0.40 |
| ρ ≥ 2 | > 300 | 30×15、50×10、50×15、50×20、100×20 | 0.20 | 0.20 |

每个工件先在目标无序比附近抽样，再随机切分工序段（段间先后固定，段内完全自由、并行分支或稀疏约束），从 256 个候选中选取最接近目标的方案。所有算例的 `FF` 仅存储直接边（无冗余边），确定性随机种子和生成参数分别记录于 [`series_C/metadata/generation_manifest_C.csv`](series_C/metadata/generation_manifest_C.csv) 与 [`series_S/metadata/generation_manifest_S.csv`](series_S/metadata/generation_manifest_S.csv)。

## 问题含义与数据格式

每个工件有若干道工序，每道工序的加工机器与正加工时间已给定。工件内部只需遵守指定的工艺先后关系（有向无环图 DAG），无固定先后关系的工序可由调度决定次序。同一工件同一时刻至多在一台机器上加工，每台机器同一时刻也至多加工一道工序，加工不可中断。`FF` 仅保存直接前驱边；若模型需要完整可达矩阵，读取后应计算传递闭包。

两个系列均提供三种等价格式，所有工件、工序、机器标识采用 **1-based 编号**：

- **统一 JSON（`data/canonical/`）**：包含 `NbJobs`、`NbMachines`、`NbOps`、`P[i][j]`（加工时间）、`M[i][j]`（唯一指定机器）、`FF[i][j][k]`（为 1 表示工件 `i` 的工序 `j` 必须先于工序 `k`）及算例元数据，无补零。
- **OPL DAT（`data/dat/`）**：保存 `InstanceName`、`NbJobs`、`NbMachines`、`NbOps`、`P`、`M`、`FF` 等 OPL 数值字段。
- **通用 TXT（`data/txt/`）**：`[OPERATIONS]` 每行为 `Job Operation Machine ProcessingTime`；`[PRECEDENCE]` 每行为 `Job PredecessorOperation SuccessorOperation`。

## 目录结构

```text
JSPSF-instances/
├── README.md
├── NOTICE.md
├── dataset_summary.json
├── series_C/
│   ├── README.md
│   ├── bounds_C.csv
│   ├── data/{canonical,dat,txt}/          # 129 × 3 = 387 个数据文件
│   └── metadata/{instances_C,generation_manifest_C,files_C}.csv
└── series_S/
    ├── README.md
    ├── bounds_S.csv
    ├── data/{canonical,dat,txt}/          # 161 × 3 = 483 个数据文件
    └── metadata/{instances_S,generation_manifest_S,files_S}.csv
```

## 来源与引用

基础加工时间和机器分配继承自 [tamy0612/JSPLIB](https://github.com/tamy0612/JSPLIB)，来源与许可说明见 [`NOTICE.md`](NOTICE.md)。引用本算例库时，请注明仓库 `JSPSF-instances`（版本 `v1.0.0`）、所属系列（`series_C` 或 `series_S`）及具体算例名称，并同时引用对应原始 JSP 算例家族文献。

---

## English summary

**JSPSF-instances** is a benchmark suite of **290 job shop scheduling with sequencing flexibility (JSPSF) instances**, cleanly organized into two separate series with independent data directories and bound tables (870 data files in JSON, OPL DAT, and TXT formats):

- **`series_C/` (Complex / hard series, 129 instances)**: hard subset excluding rectangular instances that easily reach the machine load bound, with wider per-job flexibility variation (±0.20). Bounds in [`series_C/bounds_C.csv`](series_C/bounds_C.csv) are computed from our analytical lower bound (`Analytical LB`), `MILP`, and `Heuristic` methods: **108 `optimal`**, **21 `open`**.
- **`series_S/` (Standard series, 161 instances)**: covers all 161 base JSPLIB instances (`abz`, `ft`, `la`, `orb`, `swv`, `ta`, `yn`, excluding `orb07`), with per-job unordered ratios within ±0.05 of the size/shape target. Bounds in [`series_S/bounds_S.csv`](series_S/bounds_S.csv) are computed from `Analytical LB` and `Heuristic` methods: **111 `optimal`**, **50 `open`**.

Entries marked `optimal` satisfy `lower_bound == upper_bound`; entries marked `open` report the strongest proven lower bound and the current best-known feasible makespan together with generic method labels (`lb_method`, `ub_method`). The tables contain only results of these methods; results of other solvers, such as constraint programming (CP), are not included. Publications that use this suite may therefore report better reference values or more proven optima for some `open` instances. See [`NOTICE.md`](NOTICE.md) for data provenance and attribution.
