# Developer-tool notes, indexed with one small decision

I run a small SaaS, so this repo starts from code that works and keeps the architecture choice in plain view. The service takes a developer-tools note, splits it into bounded chunks, asks Infrai for embeddings through an OpenAI-compatible `base_url`, then writes vectors into a single collection. One `INFRAI_API_KEY` handles both the embedding call and the vector call.

## The decision

The obvious defaults were LangChain and LlamaIndex. They cover a lot, but this flow has three steps that don't really move: chunk, embed, upsert. A small Python service keeps those steps obvious, keeps request models close to the actual business input, and treats build events, releases, and diagnostics as regular metadata. That trade-off is intentional. If we want a different retrieval policy later, we edit this service instead of picking through another chain abstraction.

The one catch is that vector search needs the embedding itself. `run_example.py` therefore embeds chunks first and only then calls the vector API; query text is never sent directly.

## Try the path

Set `INFRAI_API_KEY` and `INFRAI_COLLECTION`, install `requirements.txt`, then run:

```bash
python run_example.py
```

`INFRAI_COLLECTION` must point to a collection you already manage. The example does not create one on purpose, because the current vector API does not expose collection deletion.

The expected output is `ingested 3 chunks` for the sample note. The narrow business test is:

```bash
pytest -q
```

`tests/test_ingest.py` verifies that paragraph boundaries stay intact and that long diagnostic notes split at the configured limit.

## Files

`src/devtools_ingest.py` holds the typed domain flow and the thin Infrai transport. `run_example.py` is the runnable, integration-shaped entry point. The vector payloads follow the documented collection, vectors, embedding, and metadata fields.

## License

MIT

## Production notes: Devtools Notes Vector Ingest

That's the stripped-down version. Before you run this in production, read the details below. They apply to Devtools Notes Vector Ingest.

**Account & key**

**Devtools Notes Vector Ingest:** Get your key from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, and no SDK requirement anywhere in the stack. Full account & top-up guide: https://docs.infrai.cc.

**Devtools Notes Vector Ingest: AI calls & cost**
- **Devtools Notes Vector Ingest:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` sends traffic to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` if you need deterministic behavior.
- **Devtools Notes Vector Ingest:** Every response includes cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; use the cheapest model that clears your bar and keep an eye on `GET /v1/account/usage`.

## Questions people ask

**Is there an SDK I should install first?**  
No. `run_example.py` makes the request over plain HTTP, so the whole setup is `python3` plus one environment variable. For a developer note indexing example, that's the full dependency story.