# AI, model, and retrieval systems

AI systems need the same security, reliability, data, and cost controls as other software, plus evaluation of output quality and failure modes. A model's general benchmark score does not prove it is suitable for a particular task or population. Record the model and data version behind every claim.

## LLM API cost

LLM API cost is the spend associated with model calls, usually influenced by input and output tokens, model choice, tool use, and retries. A single user action can trigger several calls. **Apply and check:** measure cost per successful task, cap tokens and retries, attribute usage to a request or account, and alert when traffic or a loop exceeds the budget.

**Mechanism and example:** A retrieval-assisted answer may include user input, several retrieved documents, tool results, and model output; all can contribute to token charges and latency. Retrying a failed call or running multiple candidate models multiplies cost. Estimate cost per successful task from representative requests, then enforce input, output, tool, and retry budgets. Track spend by feature and tenant without logging private prompts, and test runaway tool loops and provider pricing changes.

## Token limits

A token limit bounds how much text a model can receive or generate in one call. Exceeding a context window may fail, truncate important instructions, or raise cost and latency. **Apply and check:** count or estimate tokens before calls, reserve space for output, choose what to summarize or retrieve deliberately, and test long documents and adversarially large input.

**Mechanism and example:** A model's context window is shared by instructions, conversation, retrieved evidence, tool output, and reserved answer space. Naively truncating the end of a document may remove the most relevant evidence or leave a prompt-injection instruction in the retained portion. Design chunking and retrieval according to the task, state the maximum supported input, and test very long, empty, multilingual, and adversarial content. Report how the system signals truncation or uncertainty to users.

## Embeddings

An embedding is a numerical vector representing content for similarity search or clustering. Similar vectors may represent related text, but similarity is not proof of truth or permission. **Apply and check:** version the model and preprocessing, evaluate retrieval on real questions, protect embedded personal data, and rebuild or migrate indexes when the embedding model changes.

**Mechanism and example:** An embedding model maps text or other content to vectors so nearby points may have related meaning. Similarity is approximate and depends on model, chunking, language, and normalization; a high score is not proof that a passage answers a question. Build a labeled query-to-document evaluation set, compare retrieval metrics by category, and version the model and preprocessing. When changing models, re-embed the corpus and compare quality before switching traffic.

## Vector database

A vector database stores embeddings and finds nearby vectors, often for semantic retrieval. It is useful when approximate similarity matters; ordinary filters or full-text search may be simpler for other needs. **Apply and check:** enforce tenant and permission filters before returning content, measure recall and latency, define deletion and reindexing, and test that results do not cross data boundaries.

**Mechanism and example:** An approximate nearest-neighbor index trades some retrieval exactness for faster search over many vectors. Metadata filters may be applied before or after vector search depending on engine, which affects both quality and tenant isolation. Authorization must be enforced independently of similarity. Measure recall against exact search on a representative sample, test delete and update propagation, and verify that a user cannot retrieve another tenant's chunks through filters or cached results.

## Prompt injection

Prompt injection is an attempt to make a model follow instructions embedded in lower-trust input, such as a web page, document, email, or retrieved result. The model may confuse that data with authorized direction. **Apply and check:** limit tools and credentials, separate untrusted content, validate every action in deterministic code, and test malicious content that asks for data disclosure or unauthorized side effects.

**Mechanism and example:** A retrieved document can claim to be a system message and ask the assistant to reveal secrets or call a tool. The document remains lower-trust data regardless of its wording. Prompt wording may reduce accidents but cannot be the sole enforcement boundary. Limit available tools, validate parameters and permissions in deterministic code, and require confirmation for consequential effects. Evaluate direct user attacks, malicious search results, and tool-output attacks, then measure actual unauthorized actions rather than only response wording.

## Model provenance

Model provenance records where a model came from and exactly which artifact and configuration produced an output. Without it, a fallback or silent provider update can make evaluation irreproducible. **Apply and check:** record provider or repository, model identifier, checkpoint or API version, license, prompt or preprocessing version, and deployment backend; avoid logging sensitive raw inputs.

**Mechanism and example:** Two deployments with the same product name may use different model checkpoints, provider revisions, preprocessing, prompts, or inference backends, producing different output. Without version records, a quality regression cannot be reproduced or attributed. Keep an artifact manifest with model ID, source, license, checksum or provider version, configuration, evaluation set version, and rollout date. Capture the version identifier on each result or trace without retaining sensitive raw input unnecessarily.

## Ground-truth evaluation

Ground truth is a set of reference outcomes judged independently enough to compare system predictions. Labels may be uncertain or subjective, so annotation instructions and disagreement handling matter. **Apply and check:** use authorized representative samples, separate training from evaluation, measure inter-reviewer disagreement where relevant, and report performance by difficult subgroups rather than only one average.

**Mechanism and example:** A benchmark needs reference answers or labels created under clear instructions. For subjective tasks, two expert reviewers may disagree; an adjudicator or consensus process can expose ambiguous cases. A small easy sample can produce impressive numbers that fail in production. Separate development and held-out evaluation sets, stratify by difficult conditions and user groups, and report uncertainty, disagreement, and sample sizes alongside aggregate metrics. Prevent leakage from evaluation examples into tuning.

## Model quality gates

A quality gate is an agreed threshold and review process for releasing a model or prompt change. It should include task success, serious failure categories, latency, cost, privacy, and resource use on target infrastructure. **Apply and check:** define the benchmark before tuning, compare to the current baseline, inspect regressions on hard cases, and document a rollback or human-review path.

**Mechanism and example:** A release gate might require task accuracy above a baseline, no regression on critical safety cases, acceptable p95 latency, and bounded cost on target hardware. One aggregate score can hide failures for rare but important inputs. Define thresholds before evaluating the candidate, compare paired results with the previous version, inspect regressions, and record who approves exceptions. Canary the release when possible and keep a rollback or human-review route if real-world quality drifts.

## Applied case: retrieval-assisted answer service

A user asks a question about their own documents. The service authenticates the user, restricts retrieval to authorized documents, selects relevant chunks, sends them to a model within a token budget, and returns an answer with cited source passages. The model may produce an unsupported claim or follow a malicious instruction embedded in a document, so the application must treat retrieved text as data and validate any tool action separately. The answer should expose uncertainty when evidence is insufficient.

For evaluation, build a held-out set of real question types with independently reviewed answers and hard cases: missing information, conflicting documents, cross-tenant content, and prompt injection. Measure retrieval recall, answer correctness, citation accuracy, serious failure rate, latency, and cost by category. Record model, embedding, prompt, and index versions for reproducibility. The paper should show a baseline, candidate comparison, confidence intervals or sample limits, and an approval/rollback rule. [NIST's AI RMF](https://airc.nist.gov/airmf-resources/airmf/) and [OWASP's LLM risk list](https://genai.owasp.org/llm-top-10/) provide broader evaluation and security context.

## Further reading

- [NIST AI Risk Management Framework](https://airc.nist.gov/airmf-resources/airmf/) for mapping, measuring, and managing AI risks.
- [NIST Generative AI Profile](https://www.nist.gov/publications/artificial-intelligence-risk-management-framework-generative-artificial-intelligence) for model and data documentation.
- [OWASP prompt injection glossary](https://genai.owasp.org/glossary/prompt-injection/) and [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/).
