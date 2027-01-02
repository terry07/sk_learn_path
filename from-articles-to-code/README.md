# From articles to code

Turning articles and posts I follow into runnable notebooks. The current
series tracks Parul Pandey's public posts and writing (LinkedIn, GitHub
`parulnith`, parulpandey.com, Towards Data Science, plus a secondary scan of
Substack, Kaggle and X), checked weekly. When a post is hands-on, the main
points and the primary sources it links become a Jupyter notebook here.
Papers that suggest a concrete experiment can also land here as notebooks.

## Notebooks

| Date | Notebook | Topic | Trigger |
| --- | --- | --- | --- |
| 2026-12-28 | [`notebooks/2026-12-28_scikit-learn-1.10-metadata-routing.ipynb`](notebooks/2026-12-28_scikit-learn-1.10-metadata-routing.ipynb) | Metadata routing in scikit-learn 1.10: auto-request of `sample_weight` and validation sets, opting a step out, `groups` + `GroupKFold`, early stopping without leakage | Parul Pandey's LinkedIn post on metadata routing in scikit-learn 1.10, pointing to Stefanie Senger's post and the 1.10 release highlights |
| 2026-12-31 | [`notebooks/2026-12-31_schedule-gap-co-training.ipynb`](notebooks/2026-12-31_schedule-gap-co-training.ipynb) | Schedule gap in co-training: fixed pseudo-label budget (100), batch sizes 2/5/10/25, two views, top-confidence selection, 20 seeds. Mean schedule gap 0.39% on breast cancer (possible ceiling effect) | Machnio et al., "Same Budget, Different Learner: Schedule Gap in Active Learning" ([arXiv:2612.37076](https://export.arxiv.org/abs/2612.37076)) |

| 2027-01-01 | [`notebooks/2027-01-01_semi-supervised-tabular.ipynb`](notebooks/2027-01-01_semi-supervised-tabular.ipynb) | Semi-supervised techniques on tabular data vs matched supervised control: self-training, co-training, label spreading at 20/40 labeled, batch schedule and 20% missingness axes, PR-AUC/recall. Co-training best PR-AUC (0.9745 @20, 0.9822 @40); TabPFN baseline guarded in code but not run in the authoring environment | Question on semi-supervised tabular techniques, following the schedule-gap experiment; references include TabPFN (Nature 2025), TabICL (ICML 2025) and controlled SSL studies |

## Running a notebook

Each notebook states its own requirements in its first cells. For the
2026-12-28 notebook: Python ≥ 3.12 and
`pip install --upgrade "scikit-learn>=1.10"`. For the 2026-12-31 notebook:
`pip install scikit-learn pandas matplotlib`. Every code cell is executed
and validated before the notebook is committed.

## Layout

- `notebooks/YYYY-MM-DD_<slug>.ipynb` — one notebook per hands-on item,
  dated by the post that triggered it.
- This README is the index; a new row is added with each notebook.
