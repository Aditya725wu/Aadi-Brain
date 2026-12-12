# S3 and Bedrock Knowledge Bases

Amazon S3 can hold source documents for a Bedrock Knowledge Base. Ingestion parses/chunks content, creates embeddings, and stores vectors in a supported vector store; at query time, relevant sources are retrieved for generation.

Use bucket policies, encryption, data classification, ingestion testing, and metadata filtering. Ensure you have rights to ingest the source documents.

## External references
- [S3 security best practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [Knowledge Bases for Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html)
