---
title: Model Inference in Amazon Bedrock
aliases:
  - Bedrock Inference
tags:
  - AWS/Bedrock
  - Generative-AI
---

# Model Inference

> [!abstract] Definition
> **Inference** is using a trained model to generate an output from new input. In Bedrock, your application sends an authorized runtime request and receives the model's response.

## Training vs. inference

| Training | Inference |
| --- | --- |
| Learns or adjusts model parameters using data | Uses already-trained parameters to process a request |
| Computationally intensive and usually performed ahead of time | Happens when an application needs a response |
| Produces a model or customized artifact | Produces text, embeddings, images, media, or structured results |

Prompting, retrieval, and tool calling are normally part of the **inference-time application flow**; they are not the same as training the base model.

## Runtime APIs

For new applications, AWS recommends the `bedrock-runtime` endpoint. API selection depends on the model and use case.

| API family | Best for | Notes |
| --- | --- | --- |
| **Converse / ConverseStream** | Multi-turn chat and a more uniform Bedrock interface | Use when supported by the selected model; `ConverseStream` streams output. |
| **InvokeModel / InvokeModelWithResponseStream** | Direct, model-specific control | Request and response bodies vary by model. |
| **Async invoke** | Long-running asynchronous generation | Submit work, then retrieve its result; media workloads are a common use case. |
| **OpenAI-compatible APIs** | Migrating applications that already use OpenAI-shaped interfaces | Check model and endpoint compatibility. |
| **Anthropic Messages API** | Existing Anthropic Messages integrations | Availability and features depend on endpoint/model support. |

### Minimal Python example: Converse

```python
import boto3

client = boto3.client("bedrock-runtime", region_name="us-west-2")

response = client.converse(
    modelId="<validated-model-or-inference-profile-id>",
    messages=[
        {"role": "user", "content": [{"text": "Explain vector embeddings in one sentence."}]}
    ],
    inferenceConfig={"maxTokens": 200, "temperature": 0.2},
)

print(response["output"]["message"]["content"][0]["text"])
```

> [!warning]
> A valid model ID alone is not sufficient. The caller needs IAM permission for the relevant inference action, model/inference-profile access in the chosen Region, and compatibility between the selected model and API.

## Inference request flow

```mermaid
sequenceDiagram
    participant App as Application
    participant IAM as IAM
    participant BR as Bedrock Runtime
    participant FM as Selected model
    App->>IAM: Sign request with AWS credentials
    App->>BR: API call + modelId + input
    BR->>FM: Run inference
    FM-->>BR: Generated output
    BR-->>App: Response or stream
```

## External references

- [Making inference requests](https://docs.aws.amazon.com/bedrock/latest/userguide/inference.html)
- [Inference using the Invoke API](https://docs.aws.amazon.com/bedrock/latest/userguide/inference-api.html)
- [APIs supported by Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/apis.html)

## Navigation

**Previous:** [[02 - Foundation Models]]  
**Next:** [[04 - Bedrock with Strands and MCP]]
