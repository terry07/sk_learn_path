# From articles to code

Turning articles and posts I follow into runnable notebooks. The current
series tracks Parul Pandey's public posts and writing (LinkedIn, GitHub
`parulnith`, parulpandey.com, Towards Data Science, plus a secondary scan of
Substack, Kaggle and X), checked weekly. When a post is hands-on, the main
points and the primary sources it links become a Jupyter notebook here.

## Notebooks

| Date | Notebook | Topic | Trigger |
| --- | --- | --- | --- |
| 2026-12-28 | [`notebooks/2026-12-28_scikit-learn-1.10-metadata-routing.ipynb`](notebooks/2026-12-28_scikit-learn-1.10-metadata-routing.ipynb) | Metadata routing in scikit-learn 1.10: auto-request of `sample_weight` and validation sets, opting a step out, `groups` + `GroupKFold`, early stopping without leakage | Parul Pandey's LinkedIn post on metadata routing in scikit-learn 1.10, pointing to Stefanie Senger's post and the 1.10 release highlights |

## Running a notebook

Each notebook states its own requirements in its first cells. For the
2026-12-28 notebook: Python ≥ 3.12 and
`pip install --upgrade "scikit-learn>=1.10"`. Every code cell is executed
and validated before the notebook is committed.

## Layout

- `notebooks/YYYY-MM-DD_<slug>.ipynb` — one notebook per hands-on item,
  dated by the post that triggered it.
- This README is the index; a new row is added with each notebook.
