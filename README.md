# Information Retrieval for Historical Newspapers

This project studies how optical character recognition (OCR) errors affect passage retrieval on ChroniclingAmericaQA, a question-answering dataset built from digitized historical newspapers. The notebook evaluates how different retrieval and query strategies rank passages relevant to each question.

## Experiments

- Index raw OCR and cleaned passage text separately with PyTerrier.
- Compare BM25 and PL2 and test Bo1 query expansion on top of BM25.
- Test whether publication dates and inferred newspaper sections improve BM25 rankings.
- Rewrite queries with FLAN-T5 to make their wording closer to historical usage, then retrieve passages with BM25.
- Evaluate ranking quality with metrics including P@1, nDCG@5, and nDCG@10.

## Findings

Cleaned text improved retrieval for both BM25 and PL2, and BM25 on cleaned text was the strongest baseline. Bo1 expansion and heuristic reranking yielded no consistent gains over BM25. FLAN-T5 query rewriting helped some questions, with results varying by query.

## Run the notebook

Use a Python environment with Java available for PyTerrier and `curl` available for the dataset download cells.

```bash
python -m pip install jupyter python-terrier pandas numpy matplotlib seaborn tqdm transformers torch
jupyter notebook
```

Open [ProjectHistoricalData.ipynb](ProjectHistoricalData.ipynb) and run the cells in order. The notebook downloads the dataset splits, builds the passage collection and relevance judgments, and indexes the text locally. It limits the evaluation to the first 10,000 test queries. The query-rewriting experiment downloads `google/flan-t5-base` on first use.

See the [final report](FinalReportIR.pdf) and [presentation](presentation.pdf) for the experimental setup and results.
