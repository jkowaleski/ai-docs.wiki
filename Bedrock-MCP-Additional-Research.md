# AWS MCP Server & Amazon Bedrock Reference

## AWS MCP Server

A managed remote Model Context Protocol (MCP) server that provides assistants and agents with secure, authenticated access to AWS services through natural language interactions.

- Consolidates capabilities from AWS Knowledge MCP and AWS API MCP into a single unified surface
- Uses Agent SOPs to set up production VPCs, deploy serverless applications, or configure monitoring across multiple AWS services
- Set up billing alerts, provision and configure infrastructure
- Make authenticated API calls

### How It Works

The MCP server runs as a remote service that your MCP-compatible client connects to over HTTPS. It operates through three layers:

1. **Agent SOPs** – Pre-built workflows that find and execute steps relevant to your task
2. **Knowledge Tools** – When the AI needs clarification, it searches AWS documentation, retrieves API references, checks regional availability, and accesses the latest AWS announcements
3. **API Tools** – Natural language requests are translated into properly formatted AWS API calls, handling authentication using your IAM credentials

---

## Agent SOPs

Pre-built, tested workflows that guide AI assistants through complex, multi-step AWS tasks.

- Well-Architected principles applied with secure defaults and error handling guidance
- Example: asking to create a production-ready VPC triggers the **Create Production VPC** Agent SOP, which guides the assistant through each step

### Deployment SOPs

Support for:
- Single page applications
- Static site generators
- Supabase-backed applications
- Static websites

---

## Tools Reference

### Agent SOP Tools

| Tool | Description |
|---|---|
| `aws___retrieve_agent_sop` | Search for Agent SOPs or retrieve detailed information about a specific SOP. Lists all available SOPs or gets the complete workflow for a particular SOP. |

### AWS Knowledge Tools

| Tool | Description |
|---|---|
| `aws___search_documentation` | Search across all AWS documentation including API references, best practices, and service guides. |
| `aws___read_documentation` | Retrieve and convert AWS documentation pages to markdown for AI consumption. |
| `aws___recommend` | Get content recommendations for AWS documentation pages based on related topics. |
| `aws___list_regions` | Retrieve a list of all AWS regions with identifiers and names. |
| `aws___get_regional_availability` | Check regional availability for services, features, SDK APIs, and CloudFormation resources. |

### AWS API Tools

| Tool | Description |
|---|---|
| `aws___call_aws` | Execute authenticated AWS API calls with syntax validation and error handling. Supports most of the 15,000+ AWS APIs with automatic credential management. |
| `aws___suggest_aws_commands` | Get descriptions and syntax help for AWS API commands. |

---

## Amazon Bedrock Features

