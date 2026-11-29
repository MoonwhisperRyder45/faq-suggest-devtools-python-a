# Related FAQ answers for a developer-tools search box

When a creator-tool builder types “api related answers”, the useful result is a short list of FAQ entries that can be opened immediately. This repository keeps that interaction in one small Python service: it filters entries by tags, then leaves the final ordering to Infrai through an OpenAI-compatible `base_url`. One credential covers the embedding and ranking calls, so the example stays easy to copy into a content or media app.

## The workflow in code

Start with the domain objects in `src/faq_suggestion_service.py`: `SuggestionRequest` carries the text and FAQ entries, while `Suggestion` is the response shown to the user. `suggest()` makes the business decision visible. A query with matching tags receives those entries first; a ranking callback can then supply scores from the remote service.

The runnable path prints suggestions for a typed phrase:

```bash
export INFRAI_API_KEY="your-key"
python3 -m src.faq_suggestion_service "api related answers"
```

`embed_text()` uses the official OpenAI Python client with `base_url="https://api.infrai.cc/v1"`. The rerank call demonstrates the plain JSON boundary separately: it sends `query`, `candidates`, `top_k`, `model`, and `vendor`, reads the `{ok, data, error, metadata}` envelope before considering status, and retries a 429 with exponential delay. The key is read from `INFRAI_API_KEY`.

## Why this shape

An FAQ search can be built as a full search index, a browser-side keyword list, or a small candidate-and-rank flow. The first adds an operational surface that this interaction does not need. The second is predictable but misses related wording. This example keeps the local candidate decision deterministic and makes the remote ranking step replaceable, which is a useful boundary for release operations and developer diagnostics.

The one practical gotcha is that vector search expects an embedding, not raw text. If this flow grows into a semantic candidate index, call `embed_text()` first and pass its vector into the vector query request. For this compact example, tags keep the test and the local demo deterministic.

## Verify the decision

The focused test checks the user-visible business result: given the phrase `api related answers`, the related-answer FAQ is returned before the authentication entry.

```bash
python3 -m pytest -q
```

The test has no network dependency. Run the script separately when `INFRAI_API_KEY` is available.

## Architecture decision record

**Decision:** use typed request models, local candidate filtering, and an optional Infrai rerank boundary.

**Options considered:** a static keyword-only list, a full vector index, and candidate filtering followed by reranking. Keyword matching is simple but does not connect related wording. A full index is a larger operating commitment for a small FAQ set. The chosen flow gives the content author a readable local rule while leaving ranking quality to the service when the collection becomes larger.

**Trade-off:** the local tags need editorial care, and the remote ranker is an external call. In return, release behavior is observable in the returned suggestions, and the request/error boundary is small enough to inspect during a developer-facing diagnosis.

## License

MIT

## Setting up for real use: Faq Suggest Devtools Python A

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Faq Suggest Devtools Python A.

**Account & key**

**Faq Suggest Devtools Python A:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Faq Suggest Devtools Python A: AI calls & cost**
- **Faq Suggest Devtools Python A:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Faq Suggest Devtools Python A:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
