## Open tools for measuring and gating clinical AI agents

Clinical AI agents read text and make decisions: who qualifies for a trial, who has a
contraindication, what happens next. Accuracy alone hides most of what matters: **who** the agent
fails, whether its **confidence** means anything, whether its **quotes** are real, and whether it
**checked before it acted**. These tools measure that, in the open, with every number
reproducible.

| Project | What it does | Status |
|---|---|---|
| [**ProtoScreen**](https://github.com/certivyn/protoscreen) | A clinical-trial eligibility screener on 3,500 synthetic patients, with equity and calibration evaluation. Shows the problem on one task. | Working pipeline and [live demo](https://protoscreen.streamlit.app) |
| [**Concordyn**](https://github.com/certivyn/concordyn) | Measures how closely any clinical agent agrees with your reference answers, by subgroup, with confidence intervals; scores agent runs step by step; checks live runs with no gold label. | [![PyPI](https://img.shields.io/pypi/v/concordyn)](https://pypi.org/project/concordyn/) `pip install concordyn` · [live demo](https://concordyn.streamlit.app) |
| [**Certivyn**](https://github.com/certivyn/certivyn) | The Measurement Gate: turns Concordyn's measurements into allow, refine or human review, with a recorded reason. A run gate for every live output and a release gate for every agent version; fails closed. | [![PyPI](https://img.shields.io/pypi/v/certivyn)](https://pypi.org/project/certivyn/) `pip install certivyn` |

**How they fit:** ProtoScreen showed the problem on one task → Concordyn measures it for any
agent → Certivyn acts on the measurement.

### What the measurements find

A screener with **95.7% accuracy** that misses **every** eligible patient with obesity: it swaps
the protocol's "BMI 40 or more" for a yes/no obesity flag. Overall accuracy hides it; the subgroup
view does not.

![Diabetes template screener misses every eligible patient with obesity](https://raw.githubusercontent.com/certivyn/concordyn/main/docs/figures/t2d_template_fnr.png)

*False-negative rate by subgroup, 3,500 synthetic patients, 95% intervals. From Concordyn's type 2
diabetes reference pack.*

Every Concordyn metric is proven on packs with faults planted on purpose: the tests require it to
find exactly what was planted, counted separately from its own code.

### Try it

In your browser, no install: **[concordyn.streamlit.app](https://concordyn.streamlit.app)**. Or on your own computer:

```bash
pip install certivyn          # brings Concordyn with it
concordyn run eligibility-screening-t2d-synthetic-v1 template --md report.md
certivyn gate-release --pack eligibility-screening-t2d-synthetic-v1 template --policy eligibility-screener --explain
```

`concordyn run` measures the screener; `certivyn gate-release` decides whether it may go live (it may
not: it must be fixed first). The reference packs come with the packages, so this works offline and
needs no API key.

### What comes next

Certivyn grows in layers, each added only after the one before it is released and tested:

| Release | Adds |
|---|---|
| **0.1** (released) | The Measurement Gate: run gate, release gate, policies, command line, MCP server |
| **0.2** (released) | Run history: a result store where each decision is chained to the one before it, so changes show; monitoring over time; access control |
| **0.3** (released) | Orchestration: a supervisor runs the loop, a critic says what to fix, and a run can wait for a person to decide. Whether the critic’s advice improves agents is [not known yet](https://github.com/certivyn/certivyn/tree/main/experiments/critic_comparison): in two pilots, too few runs were sent back to tell |
| **0.4** (out now) | [Memory](https://github.com/certivyn/certivyn/blob/main/docs/memory.md): facts an agent may keep between runs, each with its exact quote and an end date. Forgetting removes the text, and a log keeps every use |
| 0.5+ | Domain modules, starting with code migration and research |

### What's open

Everything released here is open source under the **Apache License 2.0**: ProtoScreen, Concordyn,
and the core of Certivyn. Any paid offering in future (for example a hosted service or support)
will be separate, and will not change the licence of code already released. The licence covers
the code, not the project names.

### Data and safety

All patient data in these repositories are **synthetic**. Nothing here is for clinical use, and
none of it replaces clinical validation, regulatory review or human oversight.

---

Maintained by **Emmanuel Fle Chea** ·
[LinkedIn](https://www.linkedin.com/in/emmanuel-fle-chea) ·
[X](https://x.com/EmmanuelFleChea)
