# RAG Pipeline: Scrape → Embed → Retrieve → Answer (FastAPI)

An end-to-end Retrieval-Augmented Generation (RAG) system. It scrapes product and careers pages from the KDD website, indexes them with dense embeddings in FAISS, and answers natural-language questions through a FastAPI endpoint.

## Architecture

```
scraper.py ──► kdd_data.json ──► e5-base-v2 embeddings ──► FAISS index
                                                              │
        GET /ask?query=...  ──► top-k retrieval (k=10 → 5) ──► FLAN-T5 ──► answer + context snippets
```

| Stage | Choice |
|---|---|
| Scraping | `requests` + `BeautifulSoup` (2 product categories + careers) |
| Storage | JSON (`kdd_data.json`) |
| Embeddings | [`intfloat/e5-base-v2`](https://huggingface.co/intfloat/e5-base-v2), normalised |
| Vector index | FAISS, inner product (cosine) |
| Generator | [`google/flan-t5-base`](https://huggingface.co/google/flan-t5-base) |
| API | FastAPI: `/ask` and `/health`, Swagger UI at `/docs` |

All models are ungated, so no Hugging Face token is needed.

## Run it

```bash
pip install -r requirements.txt
python scraper.py          # writes kdd_data.json (already included)
uvicorn app:app --reload   # http://127.0.0.1:8000/docs
```

Example:

```bash
curl "http://127.0.0.1:8000/ask?query=List%20the%20KDD%20product%20names"
```

## Files

| File | Purpose |
|---|---|
| `scraper.py` | Scrapes KDD pages into `kdd_data.json` |
| `app.py` | Embedding, FAISS retrieval, generation and the FastAPI app |
| `kdd_data.json` | Scraped corpus |
| `Data_Scientist_Task_Arabot_Enad_Alrougi.ipynb` | Notebook that builds and tests the full pipeline step by step |

## Notes

- If the KDD site structure changes, update the CSS selectors in `scraper.py`.
- FLAN-T5-base is small and fast, but it can give short or generic answers. A larger instruction model would improve answer quality.

## License

[MIT](LICENSE). Scraped content belongs to its original owner.
