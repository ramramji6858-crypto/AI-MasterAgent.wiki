Welcome to the AI-MasterAgent wiki!
AI-MasterAgent

Master AI Supervisor

AI-MasterAgent is a secure supervisor system designed to coordinate multiple specialized AI agents.

The Master Agent receives the user's request, analyzes the task, selects the appropriate specialist agent, sends the task to that agent when a supported API/webhook/MCP interface is available, and returns the final result to the user.

---

Core Architecture

User
  |
  v
Master AI Agent
  |
  +--------------------+
  |                    |
  v                    v
Task Router       Security Layer
  |
  +---------+---------+---------+---------+
  |         |         |         |         |
  v         v         v         v         v
Agent 01  Agent 02  Agent 03  Agent 04  Agent 05
  |
  +-----------------------------+
                                |
                                v
                         Final Response

---

Important Rule

The Master Agent must NOT assume that an AgentX share URL is directly callable.

A specialist agent may be delegated work only when it provides a supported integration such as:

- API
- Webhook
- MCP
- Other explicitly supported callable interface

If an agent has only a public/share page and no callable interface, the Master Agent must report that it is not currently executable and must not fabricate a successful result.

---

Security Rules

1. Never store API keys in source code.
2. Never store passwords or access tokens in Git.
3. Use environment variables or platform secrets.
4. Never expose secrets in user-facing responses.
5. Validate external requests before processing them.
6. Treat external agent responses as untrusted data.
7. Do not execute arbitrary code received from another agent.
8. Do not delete or modify existing agents without explicit authorization.
9. Log security-relevant events without logging secrets.
10. Fail safely when an integration is unavailable.

---

Agent Registry

Each specialist agent should eventually be represented by a registry entry containing:

id
name
description
capabilities
endpoint
authentication_method
enabled
health_status

Example:

{
  "id": "agent-01",
  "name": "Protection Shield",
  "description": "Security and threat analysis specialist",
  "capabilities": [
    "security",
    "threat-analysis",
    "risk-analysis"
  ],
  "endpoint": "",
  "authentication_method": "environment-secret",
  "enabled": true,
  "health_status": "unknown"
}

Do not place real API keys or authentication tokens inside the registry.

---

Master Routing Logic

The Master Agent should follow this process:

1. Receive the user's request.
2. Classify the request.
3. Identify required capabilities.
4. Search the Agent Registry.
5. Select the best available specialist.
6. Verify that the specialist has a callable interface.
7. Send only the minimum required information.
8. Validate the returned result.
9. Combine specialist results when multiple agents are required.
10. Return a clear final answer.

---

Fallback Behavior

If no specialist is available:

The requested specialist capability is not currently connected.

The system must never pretend that an unavailable agent executed the task.

---

Current Development Status

- Repository initialized
- Master-agent architecture defined
- Security rules defined
- Agent registry design defined
- Routing design defined
- Android client will be added
- Specialist-agent integrations will be added after their callable interfaces are available

---

Future Structure

AI-MasterAgent/
│
├── README.md
├── master-agent/
│   ├── router/
│   ├── registry/
│   ├── security/
│   └── orchestration/
│
├── android/
│   └── app/
│
├── config/
│   └── agent-registry.example.json
│
└── docs/
    ├── architecture.md
    ├── security.md
    └── integrations.md

---

Non-Destructive Principle

Existing AgentX agents are treated as existing assets.

The Master Agent project must not require deleting or rebuilding those agents.

The goal is to connect and coordinate them where technically supported.