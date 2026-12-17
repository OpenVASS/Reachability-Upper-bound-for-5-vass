# 5-VASS 可达性的复杂度上界

[English](README.md) · **简体中文**

**[5-VASS 可达性的 5-EXPSPACE 上界（PDF）](paper/5-vass-reachability-5-expspace.pdf)**

二进制编码的 5-VASS 点可达性问题属于 **5-EXPSPACE**。只要目标配置可达，就存在一条到达目标的运行，其长度至多为六重指数，塔顶是输入长度的多项式。

较早的论文 [《5-VASS 可达性的初等上界》](paper/5-vass-reachability-elementary.pdf)证明了固定高度的指数塔足以界定运行长度。5-EXPSPACE 一文进一步给出了具体的塔高。

## 为什么收录 4-VASS 和 d-VASS 论文

5-VASS 的结果是在这两篇配套论文的基础上得到的。为方便读者查阅初等上界的证明依据，我们将两篇论文一并收录。初等上界一文第 2.5 节说明了证明如何使用其中的结果。

- [《4-VASS 可达性的指数空间上界》](paper/4-vass-reachability-expspace.pdf)提供了加权平面转移方法。
- [《$`d`$-VASS 可达性的 $`\mathbf{F}_{d-3}`$ 上界》](paper/d-vass-reachability-fd-minus-3.pdf)提供了有序提取定理。

## 六维及以上的可达性结果

对于固定的 $`d \ge 6`$，[OpenVASS/Reachability-in-Fixed-Dimensions](https://github.com/OpenVASS/Reachability-in-Fixed-Dimensions) 已给出更强的结果。该工作将上界统一为 $`\mathbf{F}_{\lceil d/2 \rceil}`$，并证明了偶数维可达性问题的 $`\mathbf{F}_{d/2}`$-完备性。与本仓库配套论文中的 $`\mathbf{F}_{d-3}`$ 相比，两者在第 6、7 维的上界相同，从第 8 维起该工作的上界更紧。

## Lean

`lean/` 下为每篇论文预留了与 PDF 主文件名相同的空目录。仓库中尚无 Lean 代码。

## 参与协作

- 在 [AI 生成的新结果](ai-results/README-zh.md) 中分享新的上界、证明思路或反例。
- 在 [人工解读](human-interpretations/README-zh.md) 中补充定理与证明的阅读笔记或算例。
- 在 [论文协作](collaborative-paper/README-zh.md) 中提交修订稿，并在[贡献记录](CONTRIBUTORS.md)中注明贡献。

## AI 使用说明

每篇论文均列出时间线，并说明 ChatGPT 和 Codex 用于辅助数学探索、生成候选证明、检查证明和准备文稿。作者对论文的数学内容及其正确性承担全部责任。

## 引用

引用具体数学结果时，请注明论文题名和对应版本的 Git 提交号。[CITATION.cff](CITATION.cff) 提供整套工作论文的引用信息。

## 许可协议

© 2026 OpenVASS。本仓库内容采用[知识共享署名 4.0 国际许可协议（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)，完整条款见 [LICENSE](LICENSE)。
