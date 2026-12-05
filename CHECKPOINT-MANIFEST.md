# 检查点清单 / Checkpoint Manifest — cubic20 probe (insta-inlid)

归档时点 / Archived: 2026-12-06 (CST). 所有哈希在 box 上以 `sha256sum` 实算，本地副本回算一致。
All hashes were computed on the box with `sha256sum`; local copies re-hash identically.

## 检查点目录 / Checkpoint directory — `/data/home/eg64run/m3/results/cubic20/`

| 文件 / File | 大小 (bytes) / Size | sha256 | 入仓 / In this repo |
|---|---|---|---|
| `status.json` | 486 | `35a3b92a6392d80ace2eef1237c8d2d65d4e6758d89c296150d301a0eebca56c` | ✅ 逐字节副本 / byte-exact copy |
| `rounds.log` | 1,908,539 | `2ece37cbac1354c6fb02e5765bcc605024a27569c59f2b6071f4acf3d8cc9f76` | 📄 摘录 `rounds-log-excerpt.txt`（首 30 行 + 尾 15 行）/ excerpt |
| `added.jsonl` | 326,328,289 | `098c232daa960b51b49f85eb229241406bd8e9b5026bb58291f9da280d5febc3` | ❌ 本体未入仓（体积过大），仅登记 / body excluded (size), registered here only |

目录总大小 / Directory total: 328,237,314 bytes.

`status.json` 关键字段 / Key fields: `n=20`, `rounds=25191`（含终止轮 / including the terminating round; 完成轮次 25,190 per rounds.log), `added=3700742`, `base_clauses=492998`, `c8_path_clauses=465120`, `c8_cut_vars=3420`, `preset_c4=14535`, `forbid=[4,8,16]`, `solver=Glucose4`, `encoding="compact-c8-menger + cegar16/32"`, `started="2026-11-30T16:13:50+0000"`, `elapsed_s=224720.32`, `pid=65971`, `state="running"`（陈旧值，FATAL 退出未回写 / stale — the FATAL exit did not rewrite it).

## 驱动与代码 / Driver & code — `/data/home/eg64run/m3/`

| 文件 / File | 大小 (bytes) / Size | sha256 | 入仓 / In this repo |
|---|---|---|---|
| `run_cubic2.py` | 10,371 | `2cbcf6008663e8aa6e80d0bf5d55f951aa5ef9bda7f8fcaeb93d6ccbce8c1a92` | ✅ `code/run_cubic2.py` |
| `satenc2.py` | 6,616 | `37591f6e8226c90e02a8415847c2f81b44051b25e74e2ccea11cdca9452466fc` | ✅ `code/satenc2.py` |
| `satenc.py` | 7,108 | `7aaf79872b66006d5c248934aaed5d92f7eeff73f2028e4f01bb023ccd680ba4` | ✅ `code/satenc.py` |
| `eg64.py` | 8,949 | `bfd7ae2366264c4213540b9cfc2d3d18955549a05cebc7b9b3baae11dab31347` | ✅ `code/eg64.py` |
| `verify_final2.py` | 4,198 | `923f5271524065483ae007f7a1dba2a807187b4d657a6174f5c5a16a4eca30c9` | ✅ `code/verify_final2.py` |
| `M3_NOTE.txt` | 522 | `0eed432482e1368df7cf1e293ed83f1ad2d8cfdc15b78308902bc8b647041ea5` | ✅ 逐字节副本 / byte-exact copy |
| `cubic20_m3.out` | 699,898 | `4a0d640cc26e7f2eff1f0299e6f86a40d677b94e1fb062174bc6298391b185b8` | 📄 摘录 `driver-stdout-excerpt.txt`（首 12 行 + 尾 6 行，含 FATAL 行）/ excerpt incl. the FATAL line |

代码一致性 / Code identity: 五个 `.py` 文件本地副本与 box 副本的 md5 与 sha256 均逐项相同（md5: run_cubic2 `8bf9780ccc2528a0f268a1950474ad98`、satenc2 `454828ec347d9cf7853291c439fdcf72`、satenc `9a90c1ad8062e032ef475982130bdd08`、eg64 `e348dd876e22eb29c31744ca42bb6e56`、verify_final2 `ca5dd4eccb0966dc3400955af08d9238`）。All five code files are byte-identical between this repo and the box (md5 and sha256 both match).

未触碰 / Untouched: 立方 30（M2 线）冻结检查点与 inlid 上其余目录未动；box 上全程只读。The frozen cubic order-30 checkpoint (M2 line) and all other directories on inlid were not touched; the box was accessed read-only throughout.
