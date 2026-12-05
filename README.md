# erdos64-cubic20-probe
Erdős #64 立方图 20 阶精确编码 CEGAR 探针（检查点归档）| Erdős #64 cubic order-20 exact-encoding CEGAR probe (checkpoint archive). By DG-Industry & Muse-Zarcy.

---

## 这是什么

Erdős #64（Erdős–Gyárfás 猜想）：每个最小度 ≥3 的有限图都含长度为 2^k 的圈。本仓库归档的是该猜想**立方图 20 阶**情形的一次 SAT/CEGAR 探针运行的检查点：是否存在 20 个顶点、无 4-圈、无 8-圈、无 16-圈的立方（3-正则）图。运行于 2026-11-30 至 2026-12-03 在机器 insta-inlid 上执行，进程已终止，**无任何裁决**（详见下文终点一节）。完整的设计、证伪与数据记录见 [`进展-03.md`](进展-03.md)（里程碑 M3 报告）。

管线（`code/run_cubic2.py`）：

- **基底 CNF**：度数 =3 的基数约束 + 全部 C4 预置子句（14,535 条）+ 对称破缺 + **C8 紧凑层**；
- **C8 紧凑层**（`code/satenc2.py`）：对跖点对 Menger 割编码——对每对 {s,t} 设割变量并加 at-most-one 约束，对每条长-4 路径给一条带割文字的子句。n=20 时路径子句 465,120 条、割变量 3,420 个，比朴素子集编码（约 3.18 亿条）小约 683 倍；
- **16/32 圈 CEGAR**：候选图由 `code/eg64.py` 精确枚举其 16/32 圈并逐圈阻断（精确枚举部分）；候选须再过独立校验器 `code/verify_final2.py` 才计数。

## 编码口径（重要，决定本探针的证据等级）

M3 里程碑证明：C8 紧凑层**健全但不完备**。健全方向成立——任何模型必然真无 C8，探针给出的候选图可信；完备方向不成立——长度恰为 4 的路径族不服从覆盖数 = 打包数（Menger 等式对长度受限路径失效），间隙点对在立方图上同样存在（随机立方图抽样 237/5000 含间隙点对）。因此：

- 本管线给出的 **SAT 候选**，经独立校验器复核通过后才是真反例；
- 本管线给出的 **UNSAT 只记为「编码-UNSAT」，不构成判定**、不更新任何前沿数字。

这与精确编码的区别：主线 M1/M2 的子集编码是精确的（立方 12 阶的判定即由精确编码 + 双求解器复核得到，存于主仓 `lean-hunt-pilot`）；本探针的 C8 层为换取约 683 倍压缩而牺牲了完备性，只能作探针使用。仓库名中的「精确编码 / exact-encoding」指管线中的精确枚举与精确基底层；C8 层的实际性质以本节与 `status.json` 的 `encoding` 字段（`compact-c8-menger + cegar16/32`）为准。

## 运行终点

- 启动：2026-11-30T16:13:50Z，insta-inlid，pid 65971，求解器 Glucose4；基底子句 492,998 条。
- 进度：完成 25,190 轮 CEGAR，累计阻断子句（added）3,700,742 条，求解墙钟 224,720 秒（约 62.4 小时）。
- 终止：第 25,191 轮求解器给出一个候选，该候选通过了驱动内部的圈扫描、但**未通过独立校验器**，驱动以 `FATAL: candidate passed cycle scan but failed independent checker` 退出（见 `driver-stdout-excerpt.txt` 末尾）。该候选未经校验确认，**不构成反例**；`status.json` 的 `state` 字段仍停留在 `running`（FATAL 退出路径未回写状态，属陈旧值）。
- 结论：**无裁决**——既无经校验的反例，也无（且按上节口径不可能有）判定级 UNSAT。

## 检查点在哪

本体保留在 insta-inlid：`/data/home/eg64run/m3/results/cubic20/`，含 `status.json`、`rounds.log` 与 `added.jsonl`（3,700,742 条阻断子句的日志，326,328,289 字节——体积过大未入仓，其路径/大小/sha256 登记在 [`CHECKPOINT-MANIFEST.md`](CHECKPOINT-MANIFEST.md)）。本仓收录 `status.json` 与 `M3_NOTE.txt` 的逐字节副本、两份日志的摘录、以及与 box 上逐字节一致（md5/sha256 双核）的全部探针代码。

## 如何恢复（仅方法，恢复与否待定）

驱动自带检查点续跑：同机同目录重跑即自动载入 `status.json` 与 `added.jsonl` 日志续跑（单谱系纪律）。参考命令（**未执行**）：

```text
# on insta-inlid
cd /data/home/eg64run/m3
python3 run_cubic2.py --n 20
```

注意：直接续跑大概率会再次遇到同一个未通过校验的候选并再次 FATAL——恢复前应先诊断该候选为何未过独立校验器。另按 M3 记录的舰队纪律：若日后恢复立方 30（M2 线）运行，须先停本探针以避免内存冲突。

## 本仓文件

| 文件 | 内容 |
|---|---|
| `status.json` | 终点状态文件逐字节副本（sha256 与 box 一致） |
| `M3_NOTE.txt` | M3 代理在 box 上的留守说明逐字节副本 |
| `rounds-log-excerpt.txt` | 轮次日志首 30 行 + 尾 15 行摘录（全量文件的大小/sha256 在清单中） |
| `driver-stdout-excerpt.txt` | 驱动标准输出首 12 行 + 尾 6 行摘录（含 FATAL 行） |
| `code/` | 探针代码五件：`run_cubic2.py`（驱动）、`satenc2.py`（C8 紧凑层）、`satenc.py`、`eg64.py`（精确圈枚举）、`verify_final2.py`（独立校验器） |
| `进展-03.md` | 里程碑 M3 完整报告：紧凑编码设计、精确性证伪与探针曲线 |
| `CHECKPOINT-MANIFEST.md` | 检查点本体逐文件清单（路径/大小/sha256） |
| `BUILD-CHECK.md` | 本次归档的包含/排除清单与校验结果 |

---

## What this is

Erdős #64 (the Erdős–Gyárfás conjecture): every finite graph with minimum degree ≥ 3 contains a cycle of length 2^k. This repository archives the checkpoint of one SAT/CEGAR **probe** run at **cubic order 20**: does a cubic (3-regular) graph on 20 vertices exist with no 4-, 8- or 16-cycles? The run executed on the machine insta-inlid from 2026-11-30 to 2026-12-03; the process has terminated with **no verdict of any kind** (see "Where it stopped"). The full design, refutation and data record is in `进展-03.md` (milestone M3 report, in Chinese).

Pipeline (`code/run_cubic2.py`): a base CNF (degree-3 cardinality constraints + all 14,535 preset C4 clauses + symmetry breaking + a **compact C8 layer**), plus an exact CEGAR loop over 16/32-cycles enumerated exactly by `code/eg64.py`, with candidates re-checked by the independent checker `code/verify_final2.py`. The C8 layer (`code/satenc2.py`) is an antipodal-pair Menger-cut encoding: 465,120 path clauses and 3,420 cut variables at n=20, about 683× smaller than the naive subset encoding (~3.18×10⁸ clauses).

## Evidence status (read this before citing anything)

Milestone M3 proved the C8 compact layer **sound but incomplete**. Soundness holds — every model is genuinely C8-free, so candidates the probe returns are trustworthy. Completeness fails — families of length-4 paths do not obey covering number = packing number (Menger's theorem does not apply to length-bounded paths), and such gap pairs occur even in cubic graphs (237 of 5,000 sampled random cubic graphs). Therefore:

- a **SAT candidate** counts as a genuine counterexample only after passing the independent checker;
- an **UNSAT** outcome from this pipeline is recorded as "encoding-UNSAT" only — **never a verdict**, and it moves no frontier number.

This is the difference from the exact encodings of the main line (M1/M2), whose subset encoding is exact (the cubic order-12 verdict, obtained with exact encoding + dual-solver re-verification, lives in the main repository `lean-hunt-pilot`). The "exact-encoding" wording in this repository's name refers to the pipeline's exact enumeration and exact base layers; the C8 layer's actual status is as stated here and in the `encoding` field of `status.json` (`compact-c8-menger + cegar16/32`).

## Where it stopped

- Started 2026-11-30T16:13:50Z on insta-inlid, pid 65971, solver Glucose4; 492,998 base clauses.
- Progress: 25,190 completed CEGAR rounds; 3,700,742 accumulated blocking clauses ("added"); 224,720 s (≈62.4 h) of wall clock.
- Termination: at round 25,191 the solver produced a candidate that passed the driver's internal cycle scan but **failed the independent checker**; the driver exited with `FATAL: candidate passed cycle scan but failed independent checker` (see the end of `driver-stdout-excerpt.txt`). The candidate was never verified, so it is **not a counterexample**. The `state` field of `status.json` still reads `running` — a stale value, as the FATAL exit path did not rewrite it.
- Conclusion: **no verdict** — no verified counterexample, and (per the section above) no verdict-grade UNSAT is possible from this pipeline.

## Checkpoint location

The checkpoint body remains on insta-inlid at `/data/home/eg64run/m3/results/cubic20/`: `status.json`, `rounds.log`, and `added.jsonl` (the journal of all 3,700,742 blocking clauses, 326,328,289 bytes — too large for this repository; its path, size and sha256 are registered in `CHECKPOINT-MANIFEST.md`). This repository holds byte-exact copies of `status.json` and `M3_NOTE.txt`, excerpts of both logs, and all probe code, verified byte-identical to the box copies (md5 and sha256).

## How to resume (method only — resumption is undecided)

The driver resumes from its checkpoint automatically: relaunching it in the same directory reloads `status.json` and the `added.jsonl` journal (single-lineage discipline). Reference command (**not executed**):

```text
# on insta-inlid
cd /data/home/eg64run/m3
python3 run_cubic2.py --n 20
```

Caveat: a bare resume would most likely re-encounter the same unverified candidate and abort with the same FATAL — the checker discrepancy should be diagnosed first. Fleet note from M3: if the cubic order-30 run (M2 line) is ever resumed, this probe must be stopped first to avoid memory contention.

## Contents

See the file table in the Chinese section above; `CHECKPOINT-MANIFEST.md` registers every checkpoint file with path/size/sha256, and `BUILD-CHECK.md` records what this archive includes, what it excludes and why, and the verification results.

By DG-Industry & Muse-Zarcy.
