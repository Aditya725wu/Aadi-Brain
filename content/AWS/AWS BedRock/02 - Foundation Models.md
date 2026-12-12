---
title: Foundation Models in Amazon Bedrock
aliases:
  - Bedrock Foundation Models
tags:
  - AWS/Bedrock
  - Generative-AI
---

# Foundation Models

> [!abstract] Definition
> A **foundation model** is a model trained on a large and diverse corpus that can be used for many downstream tasks through prompting, tools, retrieval, or supported customization.

## Model types

Models are better classified by capability than brand. A single model can support more than one category.

| Type | Typical inputs → outputs | Common uses |
| --- | --- | --- |
| Text / chat | Text → text | Assistants, summarization, extraction, coding |
| Multimodal | Text, image, document, audio, or video → text/media | Document understanding, visual Q&A, media workflows |
| Embedding | Text or image → vectors | Semantic search, RAG retrieval, clustering |
| Image generation | Text/image → image | Creative assets and image editing |
| Video generation | Text/image → video | Video creation workflows |
| Speech | Speech/audio ↔ text | Transcription and voice experiences |

The exact input/output modalities, streaming support, Regions, and API compatibility are model-specific. Verify them in the Bedrock model catalog before implementation.

## How to select a model

Use an evaluation set drawn from your real task. Compare candidates on:

1. **Task fit:** reasoning, coding, extraction, retrieval, media generation, or language coverage.
2. **Capabilities:** tool use, structured output, multimodal input, streaming, prompt caching, and guardrail compatibility.
3. **Quality and safety:** accuracy, hallucination rate, refusal behavior, and policy fit.
4. **Operations:** Region availability, quotas, latency, throughput, and availability requirements.
5. **Cost:** input/output token or media pricing, caching, and any throughput commitments.

> [!tip]
> Do not select a model solely from a benchmark. Test the prompts, data, tool calls, failure modes, and latency that your application will actually use.

## Model ID

The `modelId` field identifies what Bedrock should invoke. Depending on the deployment choice, it may be:

| Resource | Value to use as `modelId` |
| --- | --- |
| Base model | The catalog's base model ID |
| Cross-Region inference | An inference profile ID |
| Provisioned model | The `provisionedModelArn` returned after provisioning |
| Custom model | Its supported identifier/ARN, commonly after provisioned throughput is configured |
| Prompt management prompt | The prompt ARN where supported |

Example (illustrative—not a guarantee that this model is available in your Region):

```python
model_id = "us.amazon.nova-premier-v1:0"
```

Model IDs, versions, and availability change. Retrieve them from the Bedrock console or APIs such as `ListFoundationModels`, `GetFoundationModel`, and `ListInferenceProfiles`; do not hard-code an example ID without validating it.

## External references

- [Using models with Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/foundation-models-reference.html)
- [Supported foundation models](https://docs.aws.amazon.com/bedrock/latest/userguide/models-supported.html)
- [Model support by Region](https://docs.aws.amazon.com/bedrock/latest/userguide/models-regions.html)

## Navigation

**Previous:** [[01 - Introduction to Amazon Bedrock]]  
**Next:** [[03 - Model Inference]]
