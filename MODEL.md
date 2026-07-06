# Model Documentation

## Approach

This project uses embedding-based nearest-neighbor classification:

1. Load labeled query examples from CSV.
2. Encode each query with a sentence embedding model.
3. Normalize embeddings.
4. Store embeddings in a FAISS index.
5. Encode a new query.
6. Search the nearest indexed examples.
7. Predict intent using weighted voting over nearest neighbors.

## Embedding model

The notebook uses:

```text
BAAI/bge-base-en-v1.5
```

This model is loaded through `sentence-transformers`.

## Vector index

The notebook uses FAISS with an inner-product index:

```text
faiss.IndexFlatIP
```

Because embeddings are normalized, inner product behaves like cosine similarity.

## Classification behavior

The classifier searches the top `k` nearest examples, then aggregates scores by intent. The predicted intent is the label with the strongest weighted similarity score.

The notebook also applies a confidence threshold. Queries with weak or ambiguous neighbor evidence can be returned as `unclassified`.

## Important parameters

| Parameter | Purpose |
| --- | --- |
| Embedding model | Controls semantic representation quality. |
| `k` | Number of nearest examples used for voting. |
| Confidence threshold | Minimum confidence needed to return a supported intent. |
| Label set | Valid output intents. |

## Rebuilding the index

Rebuild `intent.index` whenever labeled examples change:

1. Load the CSV dataset.
2. Recompute normalized embeddings.
3. Build the FAISS index.
4. Save the index artifact.
5. Format the notebook before committing changes.

Generated index artifacts are ignored by default through `.gitignore` patterns such as `*.index` and `*.faiss`.

## Notebook formatting

Use Black with Jupyter support to keep Python code cells readable and consistent:

```bash
python -m black --ipynb aeo-intent-clustering.ipynb
python -m black --check --ipynb aeo-intent-clustering.ipynb
```

## Evaluation recommendations

Maintain a small holdout set with known labels and track:

- Accuracy by label
- Confusion between similar labels
- Confidence distribution
- Percentage of queries classified as `unclassified`
- Behavior on noisy or out-of-domain queries

## Limitations

- Results depend strongly on labeled example quality.
- Imbalanced labels can bias nearest-neighbor voting.
- Similar query wording may dominate behavior if duplicates are present.
- The classifier does not learn from data unless embeddings/index are rebuilt.
- FAISS index artifacts should be regenerated after dataset or model changes.
