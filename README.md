# Abhishek Acharya

**AI engineer in Kathmandu, Nepal.** I build retrieval (RAG) and agent systems, measure how well they work, and fix bugs in open source AI and Python projects.
Open to remote roles and freelance work.

[Portfolio](https://abhishekacharya200.com.np) · [LinkedIn](https://www.linkedin.com/in/abhishek-acharya-5b187b283/) · [Email](mailto:javascript1415@gmail.com)

---

### What I'm working on

- **AI and Automation Engineer (intern) at K&A Power:** a document search and Q&A service over about 400 company documents that cut a typical lookup from about an hour to around 2 minutes, a daily tender tracker for ADB, World Bank and AIIB notices, and invoice matching for 1000+ documents a month.
- **Open source:** 84+ merged pull requests in 23+ projects, including NVIDIA NeMo Agent Toolkit, Microsoft APM, Mozilla any-llm, MTEB, Google Cloud Python and AWS SDK for pandas. Full list below.

### Featured projects

| Project | What it is | Proof |
|---|---|---|
| **Production RAG** (private, code on request) | Document search and QA: hybrid dense and BM25 search in Qdrant, LLM reranking, per document access control, cited answers | nDCG@10 **0.795** on the public BEIR SciFact benchmark (dense only: 0.646, BM25: 0.667) |
| [**Fixgate**](https://github.com/abhishekacharya200/Fixgate) | Agent that reproduces a GitHub issue in a sandbox, writes and checks a fix, and opens a PR only after a person approves the exact patch | Resolved **22 of 31** SWE-bench Verified issues (71%, partial run) at about $0.02 each |
| [**vault2okf**](https://github.com/abhishekacharya200/vault2okf) | Converts Obsidian vaults into Open Knowledge Format bundles for AI agents, then validates and repairs them | Published on [PyPI](https://pypi.org/project/vault2okf/), with a GitHub Action and pre-commit hook |
| [**RAG Gateway**](https://github.com/abhishekacharya200/RAG-Gateway) | Local server that speaks the OpenAI, Anthropic and Gemini APIs, for building and testing RAG apps | Used to run the Production RAG benchmark through local OpenAI compatible endpoints |

### Open source contributions (84+ merged)

**NVIDIA NeMo Agent Toolkit (15+)**
- LlamaIndex: Bedrock `base_url` reaches the boto3 client [#2655](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2655), `top_p` and `seed` are forwarded [#2654](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2654), the OpenAI embedder gets `api_base` [#2653](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2653)
- LangChain: Milvus content field passed as `text_field` [#2646](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2646), Exa highlights returned when text is off [#2633](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2633), local HuggingFace embedder works with its defaults [#2529](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2529)
- Milvus iterator search keeps the content field [#2632](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2632), MemMachine returns semantic memory text [#2649](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2649), Agno LiteLLM client builds without unsupported arguments [#2651](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2651)
- NIM API keys stay secret in the NVIDIA RAG config [#2647](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2647), S3 `delete_object` works on versioned buckets [#2544](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2544)
- GitHub tools: label filters [#2359](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2359), commit and tag links [#2382](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2382), a `since` validator that never ran [#2384](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2384), line numbers in plain view links [#2525](https://github.com/NVIDIA/NeMo-Agent-Toolkit/pull/2525)

**Microsoft APM (9+)**
- Uninstall exits non zero when a rebuild fails [#5422](https://github.com/microsoft/apm/pull/5422), marketplace plugins pinned to a source sha [#3534](https://github.com/microsoft/apm/pull/3534), the locked commit kept as the cached pin [#3407](https://github.com/microsoft/apm/pull/3407)
- `autocrlf=false` on fallback clones [#3409](https://github.com/microsoft/apm/pull/3409), bundled `plugin.json` uses the apm.yml version [#3408](https://github.com/microsoft/apm/pull/3408), Codex `${VAR}` env values forwarded safely [#3406](https://github.com/microsoft/apm/pull/3406), `docker run` added for options only OCI packages [#3405](https://github.com/microsoft/apm/pull/3405)
- Nested hook metadata renders as plain JSON [#3211](https://github.com/microsoft/apm/pull/3211), vacuous unit tests now assert what they name [#3750](https://github.com/microsoft/apm/pull/3750)

**Mozilla any-llm (9+)**
- `api_base` reaches the client for Cohere [#1754](https://github.com/mozilla-ai/any-llm/pull/1754), Cerebras [#1743](https://github.com/mozilla-ai/any-llm/pull/1743), Voyage [#1759](https://github.com/mozilla-ai/any-llm/pull/1759) and xAI [#1766](https://github.com/mozilla-ai/any-llm/pull/1766)
- `encoding_format` honored in Together [#1757](https://github.com/mozilla-ai/any-llm/pull/1757) and SambaNova [#1756](https://github.com/mozilla-ai/any-llm/pull/1756) embeddings, Hugging Face maps `max_completion_tokens` [#1767](https://github.com/mozilla-ai/any-llm/pull/1767), Ollama accepts a string `stop` [#1768](https://github.com/mozilla-ai/any-llm/pull/1768), SageMaker streaming no longer blocks the event loop [#1786](https://github.com/mozilla-ai/any-llm/pull/1786)

**MTEB (8+)**
- Retry budgets: OpenAI `max_retries` counts retries [#6128](https://github.com/embeddings-benchmark/mteb/pull/6128), Cohere honors it [#6132](https://github.com/embeddings-benchmark/mteb/pull/6132), Seed resets it per batch [#6262](https://github.com/embeddings-benchmark/mteb/pull/6262)
- Cohere multimodal image embeddings work [#6137](https://github.com/embeddings-benchmark/mteb/pull/6137) and queries use `search_query` [#6141](https://github.com/embeddings-benchmark/mteb/pull/6141), gemini-embedding-001 uses its native 3072 dimensions [#6136](https://github.com/embeddings-benchmark/mteb/pull/6136), Bedrock Titan token fallback runs [#6134](https://github.com/embeddings-benchmark/mteb/pull/6134), Seed1.6 fused embeddings stack correctly [#6202](https://github.com/embeddings-benchmark/mteb/pull/6202)

**Google Cloud Python (7+)**
- BigQuery paging stops sending `startIndex` with a page token [#18603](https://github.com/googleapis/google-cloud-python/pull/18603), timeout passed to the lookup after an `exists_ok` conflict [#18767](https://github.com/googleapis/google-cloud-python/pull/18767), DB-API `execute` keeps query parameters when `job_id` is given [#19202](https://github.com/googleapis/google-cloud-python/pull/19202)
- Datastore passes retry and timeout to `begin` [#18939](https://github.com/googleapis/google-cloud-python/pull/18939), SQLAlchemy BigQuery compiles `func.now()` to `CURRENT_TIMESTAMP` [#18994](https://github.com/googleapis/google-cloud-python/pull/18994)
- pandas-gbq reuses the provided `bigquery_client` [#19153](https://github.com/googleapis/google-cloud-python/pull/19153), Logging keeps the default 24 hour filter unless a timestamp is given [#18714](https://github.com/googleapis/google-cloud-python/pull/18714)

**AWS SDK for pandas (6+)**
- CloudWatch `wait_query` stops polling forever on a timed out query [#3559](https://github.com/aws/aws-sdk-pandas/pull/3559), data quality ruleset timeouts raise [#3571](https://github.com/aws/aws-sdk-pandas/pull/3571), `boto3_session` reaches follow up calls [#3552](https://github.com/aws/aws-sdk-pandas/pull/3552)
- S3 Vectors defaults to KMS [#3513](https://github.com/aws/aws-sdk-pandas/pull/3513), Timestream load errors include the message [#3574](https://github.com/aws/aws-sdk-pandas/pull/3574), Clean Rooms reads the error key [#3577](https://github.com/aws/aws-sdk-pandas/pull/3577)

**Arize OpenInference (4+)**
- Mistral AI tool definitions recorded as `llm.tools` [#4455](https://github.com/Arize-ai/openinference/pull/4455) and tool call ids on messages [#4457](https://github.com/Arize-ai/openinference/pull/4457), OpenLLMetry `tool_call_id` [#4459](https://github.com/Arize-ai/openinference/pull/4459) and reasoning and cache write token counts [#4461](https://github.com/Arize-ai/openinference/pull/4461)

**redis-py (3+)**
- JSON commands treat `path=None` as the root [#4444](https://github.com/redis/redis-py/pull/4444), search results with fields named `payload` or `score` [#4567](https://github.com/redis/redis-py/pull/4567), raw bytes from `CF.SCANDUMP` [#4574](https://github.com/redis/redis-py/pull/4574)

**More**
- Haystack Core Integrations: OpenSearch BM25 `scale_score` [#4337](https://github.com/deepset-ai/haystack-core-integrations/pull/4337), NvidiaRanker `truncate` serialization [#4321](https://github.com/deepset-ai/haystack-core-integrations/pull/4321), Bedrock ranker uses the client region [#4409](https://github.com/deepset-ai/haystack-core-integrations/pull/4409)
- LangChain Azure: prebuilt OpenAI clients get timeout and retries [#1436](https://github.com/langchain-ai/langchain-azure/pull/1436), speech tools use Entra ID credentials [#1437](https://github.com/langchain-ai/langchain-azure/pull/1437), Anthropic proxy applied [#1432](https://github.com/langchain-ai/langchain-azure/pull/1432)
- Rankify: APIRanker keeps contexts for Cohere and Mixedbread [#141](https://github.com/DataScienceUIBK/Rankify/pull/141), HyDE embeds the question [#142](https://github.com/DataScienceUIBK/Rankify/pull/142)
- Unsloth: GGUF LoRA export reads the quantization method in any case [#19113](https://github.com/unslothai/unsloth/pull/19113), Studio lists Qwen Image GGUFs as image models [#13333](https://github.com/unslothai/unsloth/pull/13333)
- CPython docs: `TextCalendar` signatures [#159516](https://github.com/python/cpython/pull/159516), `-X disable-remote-debug` spelling [#159014](https://github.com/python/cpython/pull/159014)
- LiveKit Agents: Telnyx STT honors `interim_results=False` [#8837](https://github.com/livekit/agents/pull/8837)
- CrewAI: Gemini seed and penalty settings sent in the request [#9740](https://github.com/crewAIInc/crewAI/pull/9740), OpenAI stop sequences sent on Chat Completions [#10522](https://github.com/crewAIInc/crewAI/pull/10522)
- txtai: llama.cpp vectors no longer cut inputs at 64 tokens [#1888](https://github.com/neuml/txtai/pull/1888)
- Milvus model: current Voyage models supported [#92](https://github.com/milvus-io/milvus-model/pull/92)
- LLM Compressor: deprecated a `min_tokens_per_module` option that had no effect [#3627](https://github.com/vllm-project/llm-compressor/pull/3627)
- LiteLLM: malformed Bedrock batch lines return a 400 [#45992](https://github.com/BerriAI/litellm/pull/45992)
- Presidio: YAML configs and prompt files read as UTF-8 [#2509](https://github.com/data-privacy-stack/presidio/pull/2509)
- Mozilla bedrock: correct VPN yearly saving for Poland [#17489](https://github.com/mozilla/bedrock/pull/17489)
- gitbot-hq Library: OKF Keeper listing [#114](https://github.com/gitbot-hq/Library/pull/114)

[All my merged pull requests](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aabhishekacharya200+-user%3Aabhishekacharya200&type=pullrequests)

### Tools I use

- **AI:** RAG, hybrid search, reranking, LLM evaluation, agents and tool calling, OpenAI, Claude and Gemini APIs, Ollama
- **Search and data:** Qdrant, FAISS, ChromaDB, PostgreSQL, Redis
- **Engineering:** Python, FastAPI, Django REST Framework, Node.js, TypeScript, Docker, GitHub Actions, pytest
