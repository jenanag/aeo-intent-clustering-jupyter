# Data Documentation

## Dataset

The project uses a CSV file of labeled query examples.

Current sample file:

- `sample_data.csv`

Expected notebook input may be named:

- `intent_examples.csv`

Both should use the same schema.

## Schema

| Column | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | Yes | Search query or user phrase to classify. |
| `intent` | string | Yes | Intent label assigned to the query. |

Example:

```csv
query,intent
What is SEO?,informational
Python vs Go,comparison
Buy an iPhone,transactional
Coffee shops near me,local
```

## Intent labels

| Label | Meaning |
| --- | --- |
| `informational` | User wants an explanation, definition, guide, or general knowledge. |
| `comparison` | User compares two or more products, tools, brands, or concepts. |
| `transactional` | User shows intent to buy, purchase, subscribe, download, or take action. |
| `local` | User wants a nearby service, place, or location-specific result. |
| `troubleshooting` | User needs help fixing an error, bug, or problem. |
| `commercial_investigation` | User researches options before a likely purchase decision. |
| `unclassified` | No clear supported intent, noisy examples, or out-of-scope queries. |

## Data quality guidelines

- Keep queries short and realistic.
- Avoid duplicate or near-duplicate rows unless intentionally weighting common phrasing.
- Balance labels where possible so high-volume labels do not dominate nearest-neighbor voting.
- Use `unclassified` for out-of-domain or ambiguous examples.
- Review labels before rebuilding the FAISS index.
- Keep personally identifiable information out of training data.

## Updating the dataset

1. Add or edit rows in the CSV.
2. Validate that every row has both `query` and `intent`.
3. Confirm labels match the supported label set.
4. Re-run the notebook to regenerate embeddings and the FAISS index.
5. Re-test representative queries after rebuilding.

## Versioning guidance

Small curated CSV files such as `sample_data.csv` can be committed. Large private datasets should be stored outside the repository or under ignored folders such as `data/`, `outputs/`, or `exports/`.

