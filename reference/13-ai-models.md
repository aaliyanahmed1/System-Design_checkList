# AI, model, and retrieval systems

AI systems need the same security, reliability, data, and cost controls as other software, plus evaluation of output quality and failure modes. A model's general benchmark score does not prove it is suitable for a particular task or population. Record the model and data version behind every claim.

## LLM API cost

LLM API cost is the spend associated with model calls, usually influenced by input and output tokens, model choice, tool use, and retries. A single user action can trigger several calls. **Apply and check:** measure cost per successful task, cap tokens and retries, attribute usage to a request or account, and alert when traffic or a loop exceeds the budget.

## Token limits

A token limit bounds how much text a model can receive or generate in one call. Exceeding a context window may fail, truncate important instructions, or raise cost and latency. **Apply and check:** count or estimate tokens before calls, reserve space for output, choose what to summarize or retrieve deliberately, and test long documents and adversarially large input.

## Embeddings

An embedding is a numerical vector representing content for similarity search or clustering. Similar vectors may represent related text, but similarity is not proof of truth or permission. **Apply and check:** version the model and preprocessing, evaluate retrieval on real questions, protect embedded personal data, and rebuild or migrate indexes when the embedding model changes.

## Vector database

A vector database stores embeddings and finds nearby vectors, often for semantic retrieval. It is useful when approximate similarity matters; ordinary filters or full-text search may be simpler for other needs. **Apply and check:** enforce tenant and permission filters before returning content, measure recall and latency, define deletion and reindexing, and test that results do not cross data boundaries.

## Prompt injection

Prompt injection is an attempt to make a model follow instructions embedded in lower-trust input, such as a web page, document, email, or retrieved result. The model may confuse that data with authorized direction. **Apply and check:** limit tools and credentials, separate untrusted content, validate every action in deterministic code, and test malicious content that asks for data disclosure or unauthorized side effects.

## Model provenance

Model provenance records where a model came from and exactly which artifact and configuration produced an output. Without it, a fallback or silent provider update can make evaluation irreproducible. **Apply and check:** record provider or repository, model identifier, checkpoint or API version, license, prompt or preprocessing version, and deployment backend; avoid logging sensitive raw inputs.

## Ground-truth evaluation

Ground truth is a set of reference outcomes judged independently enough to compare system predictions. Labels may be uncertain or subjective, so annotation instructions and disagreement handling matter. **Apply and check:** use authorized representative samples, separate training from evaluation, measure inter-reviewer disagreement where relevant, and report performance by difficult subgroups rather than only one average.

## Model quality gates

A quality gate is an agreed threshold and review process for releasing a model or prompt change. It should include task success, serious failure categories, latency, cost, privacy, and resource use on target infrastructure. **Apply and check:** define the benchmark before tuning, compare to the current baseline, inspect regressions on hard cases, and document a rollback or human-review path.

## Further reading

- [NIST AI Risk Management Framework](https://airc.nist.gov/airmf-resources/airmf/) for mapping, measuring, and managing AI risks.
- [NIST Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) for model and data documentation.
- [OWASP prompt injection glossary](https://genai.owasp.org/glossary/prompt-injection/) and [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/).
