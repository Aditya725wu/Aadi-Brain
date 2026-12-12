---
title: Introduction to Amazon Bedrock
aliases:
  - Amazon Bedrock Overview
tags:
  - AWS/Bedrock
  - Generative-AI
---

# Introduction to Amazon Bedrock

> [!abstract] Definition
> **Amazon Bedrock** is AWS's managed platform for building generative-AI applications with foundation models (FMs), without operating the underlying model infrastructure yourself.

## Main purpose

Bedrock provides a single AWS-managed way to access supported models from Amazon and third-party providers. It is used to build applications such as chat assistants, summarizers, content generation, retrieval-augmented generation (RAG) systems, and agents that can use tools.

Its value is not that it makes all models identical. Instead, it provides AWS identity and access management (IAM), regional deployment options, model discovery, and runtime APIs around a catalog of models.

## Basic working

```mermaid
flowchart LR
    A[Application] -->|AWS SDK / HTTPS| B[Amazon Bedrock runtime]
    B -->|model ID or inference profile| M[Foundation model]
    M -->|generated output| B
    B --> A
```

1. **Choose a model** whose modalities, features, Region, price, latency, and policy fit the use case.
2. **Enable access and IAM permissions** for the desired model/API in the target AWS Region.
3. **Send an inference request** to an Amazon Bedrock runtime API with a model ID or inference profile ID, input content, and optional inference settings.
4. **Receive the output**—for example text, structured data, embeddings, or generated media—then handle it in the application.

## Core concepts

| Concept | Meaning |
| --- | --- |
| **Foundation model (FM)** | A large, pre-trained model that can be adapted to tasks through prompting and, for supported models, customization. |
| **Model ID** | Identifier used by Bedrock to select a base model, inference profile, provisioned model, or other supported resource. |
| **Inference** | Running a trained model on input to produce output. |
| **Bedrock Runtime** | The endpoint used for inference APIs such as Converse and Invoke. |
| **Inference profile** | A routing resource that can enable cross-Region inference and throughput management for supported models. |

> [!important]
> Bedrock manages the model-serving layer. You still own application design, IAM policy, data handling, prompt/tool safety, testing, monitoring, and user authorization.

## External references

- [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Making inference requests](https://docs.aws.amazon.com/bedrock/latest/userguide/inference.html)

## Navigation

**Next:** [[02 - Foundation Models]]
