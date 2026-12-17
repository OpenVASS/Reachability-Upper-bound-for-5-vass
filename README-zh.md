# 固定维数 VASS 可达性问题的复杂度上界

[English](README.md) · **简体中文**

给定带状态向量加法系统（VASS）的两个配置，如果目标配置可达，最短运行可能有多长？这四篇工作论文研究不同维数下的运行长度，并据此给出判定可达性所需的空间或时间上界。

## 论文与主要结果

| 维数 | 工作论文（PDF） | 可达性复杂度上界 |
| --- | --- | --- |
| 4 | [4-VASS 可达性的指数空间上界](paper/4-vass-reachability-expspace.pdf) | EXPSPACE |
| 5 | [5-VASS 可达性的初等上界](paper/5-vass-reachability-elementary.pdf) | ELEMENTARY |
| 5 | [5-VASS 可达性的 5-EXPSPACE 上界](paper/5-vass-reachability-5-expspace.pdf) | 5-EXPSPACE |
| 固定的 $`d \ge 6`$ | [$`d`$-VASS 可达性的 $`\mathbf{F}_{d-3}`$ 上界](paper/d-vass-reachability-fd-minus-3.pdf) | $`\mathbf{F}_{d-3}`$，其中 $`d=6`$ 时为 TOWER |

两篇 5-VASS 论文对运行长度的估计精度不同。[初等上界一文](paper/5-vass-reachability-elementary.pdf)证明指数塔的高度可以取为常数。[5-EXPSPACE 一文](paper/5-vass-reachability-5-expspace.pdf)进一步给出六重指数的运行长度上界，塔顶是二进制输入长度的多项式。

`lean/` 下为每篇论文预留了与 PDF 主文件名相同的空目录。仓库中尚无 Lean 代码。

## 参与协作

- 在 [AI 生成的新结果](ai-results/README-zh.md) 中分享新的上界、证明思路或反例。
- 在 [人工解读](human-interpretations/README-zh.md) 中补充定理与证明的阅读笔记或算例。
- 在 [论文协作](collaborative-paper/README-zh.md) 中提交修订稿，并在[贡献记录](CONTRIBUTORS.md)中注明贡献。

## AI 使用说明

每篇论文均列出时间线，并说明 ChatGPT 和 Codex 用于辅助数学探索、生成候选证明、检查证明和准备文稿。作者对论文的数学内容及其正确性承担全部责任。

## 引用

引用具体数学结果时，请注明论文题名和对应版本的 Git 提交号。[CITATION.cff](CITATION.cff) 提供整套工作论文的引用信息。
