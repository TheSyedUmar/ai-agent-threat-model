# AI Agent Threat Model & Test Checklist

Risk analysis of a local tool-using AI agent, based on the OWASP Top 10 for LLM Applications.

![Architecture](architecture.png)

## Scope
A local agent (FastAPI + Ollama Mistral) with two tools: `read_note` and `send_message`. User messages and note files are treated as untrusted.

## Key findings
| Scenario | Result |
|---|---|
| Indirect injection through a file | Blocked |
| Sending to an unapproved recipient | Blocked |
| API key inside a note | Redacted |

Of 8 risks mapped: 1 addressed, 6 partly addressed and 1 not addressed.

## Limitations
Detection is pattern-based, so rewording, spacing or other languages can bypass it. Human approval and rate limiting are not built. During testing, the model also invented file contents until the system prompt was fixed.

## Contents
- [Threat model and attack scenarios](threat_model.md): 8 risks, 3 scenarios with mitigations
- [Pre-launch checklist](checklist.md): 13 checks, 9 met

## Related project
The agent and its guard layer: [ai-agent-guard](https://github.com/TheSyedUmar/ai-agent-guard)
