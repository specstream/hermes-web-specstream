# web-specstream

SpecStream as a `web_search` and `web_extract` backend for [Hermes Agent](https://github.com/NousResearch/hermes-agent).

- **Search**: the SpecStream Search API (`GET /v1/web-search`, $5 per 1,000 searches). Each result is the answer, a matching row or a ranked source, with the page it was read from.
- **Extract**: the SpecStream Extract API (`POST /v1/extract`, $0.80 per 1,000 pages). Up to 20 URLs a call: web pages, PDF, Word and Excel, as Markdown. A page with no text is not charged.

## Install

```
hermes plugins install https://github.com/specstream/hermes-web-specstream
hermes config set web.backend specstream
```

Hermes asks for `SPECSTREAM_API_KEY`. Create a key at https://specstream.ai/workspace (new accounts get $2 of credit, no card). You can also set `web.search_backend` or `web.extract_backend` to `specstream` on its own.

## What it sends

Search queries and the URLs given to `web_extract` go to `https://api.specstream.ai`, with the key as a Bearer token. Requests spend the SpecStream balance of that key at the prices above. No other host is contacted, and the plugin has no telemetry, background process, shell command or self-update. The key is read only through `agent.secret_scope.get_secret`.

## Develop

```
pip install pytest httpx
PYTHONPATH=/path/to/hermes-agent python -m pytest tests/test_provider.py
```

The tests replace the HTTP layer and never call the SpecStream API.

MIT licence. Support: support@specstream.ai

## Related data and plans

* Side by side: [SerpApi alternative](https://specstream.ai/alternatives/serpapi), [Exa alternative](https://specstream.ai/alternatives/exa), [Tavily alternative](https://specstream.ai/alternatives/tavily), [Firecrawl alternative](https://specstream.ai/alternatives/firecrawl)
* Open samples with DOIs: [SpecStream tools](https://zenodo.org/records/23904369) and [Open Web Authority 100K](https://zenodo.org/records/24798026)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream API collection](https://www.postman.com/specstream-9463290/specstream/collection/b1o0cmn/specstream-api)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)
