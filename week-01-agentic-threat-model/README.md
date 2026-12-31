# Financial-Services Agentic Threat Model & Containment Diagram

> **Note:** The bank and the agent described here are fictional. Nothing in this write-up depends on client or employer information.

A worked threat model of a fictional bank's internal AI agent, using STRIDE and the OWASP Top 10 for Agentic Applications, with non-human IAM boundaries, isolation controls, and kill-switch triggers.

**Sources**

- OWASP Top 10 for Agentic Applications 2026 (genai.owasp.org)
- Microsoft STRIDE threat categories

## 1. Scope and scenario

The system under review is "Ledger Assist", an internal agent at a fictional Canadian bank. Relationship managers use it to prepare client briefings. It runs on Azure OpenAI inside the bank's Azure tenant, retrieves documents from a SharePoint and vector-index knowledge base, reads client and account data through a read-only CRM and core-banking API, and can draft (but not send) emails and create CRM tasks. A human relationship manager reviews every output before it leaves the bank.

The review covers the agent runtime, its tools and the identities behind them, the retrieval sources, memory, and the logging path. It does not cover model training, because the bank uses a hosted foundation model and does not fine-tune it.

## 2. Architecture and containment diagram

Each arrow crosses a trust boundary where a control is enforced. Dashed lines are control or monitoring paths.

```mermaid
flowchart LR
  user["Relationship manager<br/>Entra ID sign-in, MFA"]
  gw["Agent gateway<br/>AuthN, prompt and output filtering, rate limits"]
  agent["Ledger Assist runtime<br/>Planner + Azure OpenAI, isolated subnet"]
  policy["Tool policy engine<br/>Allow-list, argument validation, human approval"]
  crm["CRM and core-banking API<br/>Read-only, on-behalf-of token"]
  kb["Knowledge base<br/>SharePoint + vector index, per-user trimming"]
  mail["Email draft / CRM task<br/>Draft only, no send permission"]
  mem["Session memory<br/>Per-user, expires, write-validated"]
  kill["Kill switch<br/>Disable agent identity, tools, or gateway"]
  siem["SIEM and audit log<br/>Prompts, tool calls, tokens, outputs"]

  user -->|request| gw
  gw -->|filtered prompt| agent
  agent -->|tool call| policy
  policy -->|read| crm
  policy -->|retrieve| kb
  policy -->|draft| mail
  agent -->|"read / write"| mem
  kill -.->|stop| agent
  agent -.->|telemetry| siem
  policy -.->|tool logs| siem
```

## 3. Assets and trust boundaries

| Asset or boundary | Why it matters | Primary control |
| --- | --- | --- |
| Client and account data | Personal and financial information under privacy law and OSFI expectations | Read-only API, on-behalf-of access, field masking |
| Agent identity (managed identity or service principal) | A non-human identity that can reach many systems if over-permissioned | Least privilege, no standing write roles, short-lived tokens |
| Knowledge base | Retrieved text can carry injected instructions | Per-user permission trimming, source allow-list, content labelling |
| Tool layer | Where a hijacked agent turns words into actions | Policy engine outside the model, allow-listed tools and arguments |
| Memory | Poisoned memory affects later sessions | Per-user scope, expiry, validation before write |
| Logs | Needed to reconstruct what the agent did and why | Immutable storage, prompt and tool-call capture, retention |

## 4. Threats and containment

| Threat | STRIDE | OWASP Agentic | Example in this scenario | Containment |
| --- | --- | --- | --- | --- |
| Indirect prompt injection | Tampering | ASI01 Goal Hijack | A client email or uploaded PDF tells the agent to export client data | Treat retrieved content as data, filter inputs, block outbound channels |
| Tool misuse | Elevation of privilege | ASI02 Tool Misuse | Agent calls the CRM with a broad query across all clients | Argument validation, per-user scoping, query limits |
| Over-privileged agent identity | Elevation of privilege | ASI03 Identity and Privilege Abuse | Agent's service principal holds write or admin roles | Least privilege, on-behalf-of tokens, access reviews |
| Compromised tool or connector | Tampering | ASI04 Supply Chain | A third-party MCP server or connector is altered | Approved connector registry, version pinning, integrity checks |
| Unexpected code execution | Elevation of privilege | ASI05 RCE | Agent-generated code runs in a shared environment | No code execution tool, or sandboxed execution with no network |
| Memory poisoning | Tampering | ASI06 Memory Poisoning | Malicious instruction stored and reused in later briefings | Validate writes, per-user memory, expiry, review |
| Data leakage in output | Information disclosure | ASI02 / ASI09 | Briefing includes another client's data or internal notes | Permission trimming at retrieval, output filtering, DLP |
| Unlogged actions | Repudiation | ASI10 Rogue Agents | No record of which tool calls the agent made | Full tool-call logging tied to user and agent identity |
| Runaway loops or cost | Denial of service | ASI08 Cascading Failures | Agent retries tool calls repeatedly | Step limits, rate limits, budget caps |
| Over-trust by reviewer | Spoofing (of authority) | ASI09 Trust Exploitation | Manager accepts a confident but wrong briefing | Citations to source records, reviewer training |

## 5. Non-human IAM boundaries

- The agent has its own managed identity, separate from any human account, and that identity is registered in the bank's non-human identity inventory.
- Data access uses on-behalf-of tokens so the agent can never see more than the signed-in relationship manager can see.
- Tool permissions are read-only by default. Any write (email, CRM update) is limited to drafts and needs human approval.
- Tokens are short-lived, scoped to one tool, and issued per session rather than stored in the agent.
- No secrets in prompts, memory, or logs. Credentials live in a vault and are fetched at runtime.
- Quarterly access reviews cover the agent identity the same way they cover privileged human accounts.

## 6. Network and data isolation

- The agent runtime sits in its own subnet with private endpoints to Azure OpenAI, the knowledge base, and internal APIs.
- No direct internet egress from the agent. Outbound calls go through an egress proxy with an allow-list.
- Retrieval enforces the user's document permissions, so the index cannot widen access.
- Production client data is not copied into development or test environments without masking.
- Separate environments for development, test, and production, each with its own agent identity.

## 7. Kill-switch triggers

| Trigger | Automatic response | Owner |
| --- | --- | --- |
| Prompt-injection detector flags a retrieved document or user input | Block the tool call, quarantine the session, alert | Security operations |
| Agent attempts a tool or action outside its allow-list | Deny, log, and suspend the agent identity after repeated attempts | Security operations |
| Output DLP detects client data leaving approved channels | Block output, notify data owner | Data protection |
| Sudden spike in tool calls, errors, or token spend | Throttle, then disable the agent | Platform engineering |
| Compromised connector or model endpoint announced | Disable that tool at the policy engine | Third-party risk and platform |
| Manual decision by the business or risk owner | Turn off the agent at the gateway | Agent business owner |

The kill switch should be tested like a disaster-recovery step: confirm who can trigger it, how long it takes, and how the agent is safely brought back.

## 8. How to present it in an interview

1. Start with the business use and what could go wrong for clients, not the framework names.
2. Walk through the diagram and point to the trust boundaries where controls sit.
3. Explain why enforcement lives outside the model, in identity, the policy engine, and the network.
4. Close with the kill switch and the evidence an auditor or regulator would ask for.
