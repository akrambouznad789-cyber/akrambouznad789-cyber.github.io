# Akram Bouznad · showcase

The site: **https://akrambouznad789-cyber.github.io/**

One page, in French and in English, that presents his work in four tabs. Each tab sums up a project and links to the repository that holds it.

| Tab | What it presents | The details |
|---|---|---|
| Digital twin | The resilience of Québec's road network (research at CIRANO, with Transport Canada and Québec's MTMD) | [projet-resilience-cirano](https://github.com/akrambouznad789-cyber/projet-resilience-cirano) |
| Transport Canada | The value of trucking between provinces | [projet-interfaces-cirano](https://github.com/akrambouznad789-cyber/projet-interfaces-cirano) |
| AI class | The Intensive AI Engineering Class, 140 days, its projects | [intensive-ai-engineering-class](https://github.com/akrambouznad789-cyber/intensive-ai-engineering-class) |
| Inference class | The Intensive Inference Engineering Class, 140 days, its labs | [intensive-inference-engineering-class](https://github.com/akrambouznad789-cyber/intensive-inference-engineering-class) |

The two class tabs read their progress directly from the published route of each class (the block of published days and the block of phases), so they never need to be updated by hand.

## Repository contents
| Path | Role |
|---|---|
| `docs/index.html` | The page, served by GitHub Pages |
| `outils/verifier_avant_publication.py` | Checks run before each publication (links, placeholders, private words) |
| `outils/capturer_page.py` | Screenshots to review the rendering |
| `tests/` | The tests of the checker |

Check: `python -m pytest`, then `python outils/verifier_avant_publication.py`.

Layout and text of this page: the AI assistant, from the published projects. Projects, code and words: Akram.
