# 归档构建记录 / Build Check — erdos64-cubic20-probe archive

- 归档日期 / Date: 2026-12-06 (CST)
- 来源 / Source: insta-inlid `/data/home/eg64run/m3/`（只读拉取 / read-only pull）+ 本地 `06-erdos64/` 代码与 M3 报告
- 目标 / Target: `DongGe0917/erdos64-cubic20-probe` @ `main`；推送前远端 head / remote head before push: `9863cddd125ebdb30874084e5af75d75e95efebb`（Initial commit，仅一行版 README / placeholder README only）
- 说明 / Note: 本包的 `README.md` 按归档要求以完整双语版替换初始一行版 README，顶部保留原有一行双语说明与署名。The full bilingual README replaces the initial one-line README as specified for this archive, keeping the original description line and byline at the top.

## 包含 / Included (13 files, 76,176 bytes total)

| 路径 / Path | 大小 (bytes) | 校验 / Verification |
|---|---|---|
| `README.md` | 9,947 | 新写双语版 / newly written bilingual |
| `BUILD-CHECK.md` | （本文件 / this file） | — |
| `CHECKPOINT-MANIFEST.md` | 3,359 | 哈希均在 box 实算 / hashes computed on the box |
| `status.json` | 486 | sha256 与 box 一致 / matches box: `35a3b92a…ca56c` |
| `M3_NOTE.txt` | 522 | sha256 与 box 一致 / matches box: `0eed4324…41ea5` |
| `rounds-log-excerpt.txt` | 3,442 | 摘录行逐字节取自 box 原文件 / excerpt lines byte-exact from box |
| `driver-stdout-excerpt.txt` | 1,341 | 同上 / same |
| `code/run_cubic2.py` | 10,371 | md5+sha256 与 box 一致 / identical to box |
| `code/satenc2.py` | 6,616 | 同上 / identical |
| `code/satenc.py` | 7,108 | 同上 / identical |
| `code/eg64.py` | 8,949 | 同上 / identical |
| `code/verify_final2.py` | 4,198 | 同上 / identical |
| `进展-03.md` | 15,279 | 本地 M3 里程碑报告原件 / local M3 report, original |

## 排除 / Excluded

| 对象 / Item | 大小 | 原因 / Reason |
|---|---|---|
| `added.jsonl`（检查点本体，3,700,742 条阻断子句日志） | 326,328,289 B | 体积过大，不入仓；本体留在 inlid `/data/home/eg64run/m3/results/cubic20/`，sha256 `098c232daa960b51b49f85eb229241406bd8e9b5026bb58291f9da280d5febc3` 已登记于 `CHECKPOINT-MANIFEST.md`（沿用主仓 update-10 的大体积原始数据排除口径）。Too large for the repo; body stays on inlid, sha256 registered in the manifest (same exclusion policy as the main repo's update-10). |
| `rounds.log` 全量 / full | 1,908,539 B | 只入摘录（首 30 + 尾 15 行）；全量 sha256 `2ece37cb…f76` 已登记。Excerpt only; full hash registered. |
| `cubic20_m3.out` 全量 / full | 699,898 B | 只入摘录（首 12 + 尾 6 行，含 FATAL 行）；全量 sha256 `4a0d640c…85b8` 已登记。Excerpt only, incl. the FATAL line; full hash registered. |
| 立方 14/16 缩放探针输出（`cubic14_m3.out` / `cubic16_m3.out`，各 72 B） | — | 不属本探针归档范围；其状态记录在 `进展-03.md` §4.2。Out of scope for this archive; their state is recorded in 进展-03 §4.2. |
| 立方 30（M2 线）检查点 | — | 冻结，禁区，未触碰。Frozen, off-limits, untouched. |

## 校验结果 / Verification results

- `status.json`、`M3_NOTE.txt`：经 base64 通道逐字节拉回，本地 sha256 与 box 实算值逐项相同。
  Pulled byte-exact via base64; local sha256 matches the box-computed values.
- 五个代码文件：本地副本与 box 副本 md5、sha256 双口径逐项相同（数值见 `CHECKPOINT-MANIFEST.md`）。
  All five code files: md5 and sha256 identical between local copies and box copies.
- 行数核对 / Line counts: `rounds.log` = 25,190 行（与完成轮次一致）；`added.jsonl` = 3,700,742 行（与 `status.json` 的 `added` 计数一致，一行一条阻断子句）。
  rounds.log has exactly 25,190 lines (one per completed round); added.jsonl has exactly 3,700,742 lines (matching the `added` counter, one blocking clause per line).
- 终点事实核对 / End-state facts: `cubic20_m3.out` 尾行 `FATAL: candidate passed cycle scan but failed independent checker` 与 rounds.log 尾行（round 25190, total 3700742）互相印证；`status.json` 的 `state="running"` 为陈旧值。
  The FATAL tail line and the rounds.log tail (round 25190, total 3,700,742) corroborate each other; the `state` field in status.json is stale.
- 推送后回读 / Post-push read-back: 见推送执行记录（远端 head 与文件清单核对一致后方记完成）。
  Recorded after the push: remote head and file list read back and compared.

By DG-Industry & Muse-Zarcy.
