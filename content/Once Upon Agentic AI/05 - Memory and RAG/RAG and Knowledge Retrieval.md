---
title: RAG and Knowledge Retrieval
tags: [AWS, Agentic-AI, RAG, Knowledge-Base, Vector-Database, Amazon-Bedrock]
workshop: Once Upon Agentic AI
---

# RAG and Knowledge Retrieval

## 1. What is RAG?

**Retrieval-Augmented Generation (RAG)** retrieves relevant information from external knowledge sources before a language model generates a response. It gives the model current or private context during inference; it does not necessarily retrain the model.

> [!IMPORTANT]
> RAG can improve grounding, but it does not guarantee correctness. Retrieval quality and the model's use of the retrieved context must both be evaluated.

## 2. Why use RAG?

Language models can have outdated knowledge, do not automatically know private organizational documents, and may produce unsupported answers. RAG connects an application to maintained source material without retraining whenever that material changes.

```mermaid
flowchart LR
  Q[User question] --> R[Retrieval system]
  R <--> K[(Knowledge base)]
  R --> C[Relevant context]
  Q --> M[LLM]
  C --> M
  M --> A[Grounded answer + citations]
```

## 3. Retrieval, augmentation, generation

| Component | Responsibility |
|---|---|
| Retrieval | Finds relevant source information |
| Augmentation | Adds the selected information to the model context |
| Generation | Produces an answer using that context |

## 4. How a vector-based RAG system works

### Ingestion and indexing

```mermaid
flowchart LR
  D[Source documents] --> P[Parse] --> C[Chunk] --> E[Embedding model] --> V[(Vector database)]
```

During ingestion, preserve each chunk's text plus source, chunk ID, edition, access-control, and other useful metadata.

### Retrieval and generation

```mermaid
flowchart LR
  Q[Question] --> E[Embed query] --> S[Similarity search + metadata filters]
  V[(Vector database)] --> S
  S --> C[Relevant chunks]
  C --> P[Augmented prompt]
  Q --> P
  P --> L[LLM] --> A[Answer]
```

1. Embed the question.
2. Search for relevant chunks, applying authorization and metadata filters.
3. Add selected context to the prompt.
4. Generate an answer with source references where possible.

## 5. Chunking

Chunking divides a large document into smaller retrievable sections. It improves relevance, reduces unnecessary context, helps stay within context windows, and can reduce token use. Select chunk size and overlap based on the source structure and evaluate their effect on retrieval.

```mermaid
flowchart TD
  R[Game rulebook] --> C[Combat rules]
  R --> H[Character creation]
  R --> M[Movement rules]
  R --> S[Spell rules]
```

## 6. Embeddings and vector databases

An **embedding** is a numerical vector representation of content. Similar meanings tend to produce vectors that are closer in embedding space. A vector database stores embeddings and performs similarity-based search, often finding related concepts when exact keywords differ.

| Example technology | Role |
|---|---|
| ChromaDB | Local vector database for experimentation |
| Amazon OpenSearch | Managed search/vector option |
| pgvector | Vector search extension for PostgreSQL |
| FAISS | Vector-search library |

> [!NOTE]
> Embedding models represent information numerically; generative models produce responses. They solve different problems.

See [[ChromaDB and Embeddings]].

## 7. Workshop example: Rules Agent

The Game Master delegates game-rule questions to a Rules Agent. The Rules Agent retrieves relevant rule chunks, uses the model to form a grounded explanation, and returns that explanation to the Game Master.

```mermaid
flowchart TD
  P[Player] <--> G[Game Master Agent]
  G <-->|A2A| R[Rules Agent]
  R <--> K[Knowledge retrieval]
  K <--> V[(Vector database)]
  R <--> L[Language model]
```

This keeps rule retrieval separate from narrative control and reduces reliance on a model's latent knowledge.

## 8. Amazon Bedrock Knowledge Bases

Amazon Bedrock Knowledge Bases provides managed ingestion and retrieval capabilities for RAG applications. Amazon S3 can hold source documents; an embedding model and supported vector store enable similarity retrieval; IAM controls access.

```mermaid
flowchart LR
  D[Rule documents] --> S[Amazon S3] --> I[Knowledge Base ingestion]
  I --> V[(Vector store)]
  R[Rules Agent] --> K[Knowledge Base retrieval] --> V
  K --> R
  R <--> M[Foundation model]
```

| Technology | Responsibility |
|---|---|
| Amazon S3 | Original source documents |
| Vector store | Embeddings and similarity search |
| Bedrock Knowledge Bases | Ingestion and retrieval coordination |
| Amazon Bedrock | Model access |
| IAM | Resource access control |

## 9. RAG, memory, and fine-tuning

| RAG | Agent memory | Fine-tuning |
|---|---|---|
| Retrieves external knowledge | Keeps relevant past context | Changes model parameters |
| Good for game rules and documents | Good for conversation continuity | Good for learned behavioural adaptation |
| Updated by reindexing | Changes over time | Requires a training process |

Authoritative character attributes belong in an application database, not model memory. See [[Memory vs Application State]].

## 10. Evaluation and safety

### Retrieval evaluation
- Was the correct source retrieved?
- Were chunks relevant and complete?
- Were access filters applied correctly?

### Generation evaluation
- Is the answer supported by retrieved content?
- Does it introduce unsupported information?
- Do citations identify the right source?

RAG reduces—not eliminates—the risk of hallucination. Test both retrieval and generation with realistic questions, adversarial queries, and source updates.

## 11. Workshop status

- [x] Understand RAG architecture, embeddings, ChromaDB, and the Rules Agent
- [x] Explore Amazon Bedrock Knowledge Bases
- [ ] Complete cloud Rules Agent integration
- [ ] Resolve S3 and IAM permission issues
- [ ] Evaluate retrieval accuracy and latency

## Key takeaways

- RAG grounds a model with retrieved external knowledge.
- Chunking and embeddings make source content searchable.
- Retrieval quality directly affects answer quality.
- RAG, memory, and application state have different responsibilities.

## Related Notes

- [[Agentic AI vs Generative AI]]
- [[Amazon Bedrock and Nova Lite]]
- [[Rules Agent]]
- [[AgentCore Memory]]
- [[S3 and Bedrock Knowledge Bases]]
- [[IAM and SigV4]]

## External References

- [Amazon Bedrock Knowledge Bases](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
- [How Knowledge Bases Work](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-how-it-works.html)
- [ChromaDB Documentation](https://docs.trychroma.com/)
