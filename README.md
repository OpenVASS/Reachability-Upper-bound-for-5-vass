# Upper Bounds for VASS Reachability in Fixed Dimensions

**English** · [简体中文](README-zh.md)

How long can the shortest run between two configurations be? These four working papers study that question for vector addition systems with states (VASS) and derive upper bounds on the space or time needed to decide reachability.

## Papers and main results

| Dimension | Working paper (PDF) | Upper bound for reachability |
| --- | --- | --- |
| 4 | [An Exponential-Space Upper Bound for 4-VASS Reachability](paper/4-vass-reachability-expspace.pdf) | EXPSPACE |
| 5 | [An Elementary Upper Bound for 5-VASS Reachability](paper/5-vass-reachability-elementary.pdf) | ELEMENTARY |
| 5 | [A 5-EXPSPACE Upper Bound for 5-VASS Reachability](paper/5-vass-reachability-5-expspace.pdf) | 5-EXPSPACE |
| Fixed $`d \ge 6`$ | [An $`\mathbf{F}_{d-3}`$ Upper Bound for Reachability in $`d`$-VASS](paper/d-vass-reachability-fd-minus-3.pdf) | $`\mathbf{F}_{d-3}`$, with TOWER at $`d=6`$ |

The two 5-VASS papers give different levels of detail about the bound. The [elementary bound](paper/5-vass-reachability-elementary.pdf) establishes a fixed tower height. The [5-EXPSPACE bound](paper/5-vass-reachability-5-expspace.pdf) gives an explicit height of six for the run length, with a polynomial in the binary input size at the top.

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
