# Workshop Setup

## Checklist
- Install Python and create a virtual environment.
- Configure AWS credentials through the standard credential chain; never commit them.
- Install `strands-agents`, `boto3`, MCP, and FastMCP packages as required.
- Select an AWS Region that supports the intended Bedrock model.
- Confirm IAM permits only necessary runtime actions.

```bash
python -m venv .venv
# PowerShell: .\.venv\Scripts\Activate.ps1
pip install strands-agents boto3 mcp fastmcp
```

> [!warning]
> Pin and audit dependencies in a real project.

## External references
- [Strands installation](https://strandsagents.com/docs/user-guide/quickstart/)
- [AWS credential configuration](https://docs.aws.amazon.com/sdkref/latest/guide/creds-config-files.html)
