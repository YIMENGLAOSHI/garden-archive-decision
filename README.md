# H11 冷归档介质成本-可靠性决策模型 · 千界花园（H 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Markdown` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-archive-decision/commits/main) · **千界花园 H11 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

不造介质：对 LTO 磁带、蓝光、5D 玻璃、HAMR 近线盘做 **TCO/寿命/吞吐/能耗的公开决策模型**（含灵敏度分析与数据来源分级），输出「什么场景该选什么」的可复核结论。

**文档**：docs/立项说明书.md、docs/数据纪律.md、docs/复用矩阵.md、templates/、ledger/。**专利**：patents/ 专利模板判定：不立 —— 决策模型属分析方法/智力规则，且全部输入来自公开数据，无技术方案客体；以 CC BY 公开更有价值

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 冷归档介质成本-可靠性决策模型 |
| 所属体系 | 千界花园 H11 系 |
| 主语言 | Markdown |
| 提交 / 最近推送 | 13 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `patents/` `templates/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `docs/` | 立项说明书、数据纪律、复用矩阵、数据来源分级表 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 语法与结构自检（与 CI 一致）
python3 -m compileall -q .

# 台账校验（与 CI 的 ledger validation 步骤一致）
python3 - <<'PY'
import csv
rows = list(csv.reader(open("ledger/ledger.csv", encoding="utf-8")))
h = rows[0]
need = ["record_id", "research_phase", "operator", "verdict", "notes"]
assert all(c in h for c in need), "ledger 缺少列"
assert all(len(r) == len(h) for r in rows[1:]), "行长度不一致"
assert all(r[h.index("verdict")] in ("通过", "未通过", "跳过", "受阻", "未运行") for r in rows[1:]), "verdict 不在五态内"
assert all(r[h.index("research_phase")] in ("Exploratory", "Confirmatory")
           for r in rows[1:]), "research_phase 非法"
print("ledger OK (%d rows)" % (len(rows) - 1))
PY
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-enclosure](https://github.com/YIMENGLAOSHI/garden-enclosure) | HAMR 采购验证工作包 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
