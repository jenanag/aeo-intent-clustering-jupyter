# AEO Intent Clustering Jupyter

A small Jupyter-based prototype for classifying search queries into intent categories using sentence embeddings and FAISS nearest-neighbor search.

The notebook embeds labeled example queries, stores them in a FAISS index, and classifies new queries by weighted voting over the nearest labeled examples.

## Project structure

```text
.
├── aeo-intent-clustering.ipynb  # Main notebook
├── sample_data.csv              # Labeled query examples
├── intent.index                 # Generated FAISS index artifact
├── requirements.txt             # Python dependencies
├── DATA.md                      # Dataset documentation
├── MODEL.md                     # Model and classification notes
└── .gitignore
```

## Requirements

- Python 3.10 or newer recommended
- Jupyter Notebook or JupyterLab
- Internet access on first run to download the embedding model

Install dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
pip install -r requirements.txt
python -m ipykernel install --user --name aeo-intent-clustering --display-name "AEO Intent Clustering"
```

## Usage

1. Open `aeo-intent-clustering.ipynb` in Jupyter or the IDE.
2. Select the project virtual environment/kernel.
3. Run the notebook cells from top to bottom.
4. Use the notebook classification function to test new queries.

## Code formatting

Notebook Python cells are formatted with Black's Jupyter support.

Format the notebook:

```bash
python -m black --ipynb aeo-intent-clustering.ipynb
```

Check formatting without modifying files:

```bash
python -m black --check --ipynb aeo-intent-clustering.ipynb
```

Run the formatter before committing notebook changes.

Example intent labels in `sample_data.csv` include:

- `informational`
- `comparison`
- `transactional`
- `local`
- `troubleshooting`
- `commercial_investigation`
- `unclassified`

## Data file note

This repository contains `sample_data.csv` with the expected `query,intent` schema.

## Generated artifacts

`intent.index` is a generated FAISS index. It can be rebuilt by rerunning the notebook after loading the labeled examples.

New FAISS index outputs are ignored by `.gitignore` using `*.index` and `*.faiss` patterns. If you intentionally want to version a generated index, add it explicitly with `git add -f intent.index`.

## Documentation

- See `DATA.md` for dataset schema and maintenance guidance.
- See `MODEL.md` for embedding, indexing, and classification details.
