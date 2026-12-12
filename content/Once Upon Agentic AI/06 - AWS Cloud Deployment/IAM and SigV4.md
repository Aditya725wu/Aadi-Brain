# IAM and SigV4

IAM controls who can invoke Bedrock and AgentCore resources. AWS Signature Version 4 (SigV4) signs an AWS API request using credentials, helping AWS authenticate the caller and verify request integrity.

Apply least privilege: scope actions, Regions, and resources; separate runtime execution roles from deployment roles; and use short-lived credentials where possible.

## External references
- [IAM best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [SigV4 signing process](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html)
