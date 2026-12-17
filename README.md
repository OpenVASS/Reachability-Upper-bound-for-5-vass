# Reachability Upper Bound for 5-VASS

**English** · [简体中文](README-zh.md)

**[A 5-EXPSPACE Upper Bound for 5-VASS Reachability (PDF)](paper/5-vass-reachability-5-expspace.pdf)**

Point reachability in binary 5-VASS belongs to **5-EXPSPACE**. Whenever the target is reachable, there is a run whose length is bounded by a tower of six exponentials over a polynomial in the input size.

The earlier paper [An Elementary Upper Bound for 5-VASS Reachability](paper/5-vass-reachability-elementary.pdf) establishes that a tower of fixed height suffices. The 5-EXPSPACE paper makes this height explicit.

## Why the 4-VASS and d-VASS papers are included

The 5-VASS results grew out of these two companion papers. We include both so readers can follow the proof of the elementary upper bound. Section 2.5 of that paper describes how it uses the following results.

- [An Exponential-Space Upper Bound for 4-VASS Reachability](paper/4-vass-reachability-expspace.pdf) supplies the weighted planar transfer argument.
- [An $`\mathbf{F}_{d-3}`$ Upper Bound for Reachability in $`d`$-VASS](paper/d-vass-reachability-fd-minus-3.pdf) supplies the ordered extraction theorem.

## Reachability in dimensions six and higher

For fixed $`d \ge 6`$, see [OpenVASS/Reachability-in-Fixed-Dimensions](https://github.com/OpenVASS/Reachability-in-Fixed-Dimensions) for stronger results. It gives an upper bound of $`\mathbf{F}_{\lceil d/2 \rceil}`$ and proves $`\mathbf{F}_{d/2}`$-completeness for even $`d`$. The upper bound matches the $`\mathbf{F}_{d-3}`$ bound in the companion paper at $`d=6,7`$ and improves it for every $`d \ge 8`$.

## Lean

Each paper has an empty directory under `lean/` with the same name as the PDF stem. This collection contains no Lean code.

## How to contribute

- Share [AI-generated results](ai-results/), including new bounds, proof ideas and counterexamples.
- Add [reading notes and worked examples](human-interpretations/) for a particular theorem or proof.
- Submit [manuscript revisions](collaborative-paper/) and record [contributions](CONTRIBUTORS.md).

## AI disclosure

Each manuscript includes a timeline and the following disclosure.

> ChatGPT and Codex were used to assist with mathematical exploration, candidate proof generation, proof checking, and manuscript preparation. The authors take full responsibility for the mathematical content and correctness of this work.

## Citation

For a mathematical result, cite the individual paper and identify the revision by its Git commit. [CITATION.cff](CITATION.cff) describes the collection.

## License

© 2026 OpenVASS. This repository is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.en). See [LICENSE](LICENSE) for the full terms.
