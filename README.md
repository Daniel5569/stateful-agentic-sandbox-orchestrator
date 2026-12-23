# Stateful Agentic Sandbox Orchestrator

Send a command, have it checked against written rules, run it later in the background, and read a record of everything that happened.

This is a portfolio demonstration of a job queue for commands sent by software agents. There is no online demo.

![Web page with the command form, the list of events and the output panel](docs/screenshot.png)

*The web page is a preview with fixed sample values. Its buttons do not call the API.*

## How it works

1. A program sends a command and a policy, a short file that lists forbidden commands.
2. The gateway checks the command. If it breaks the rules, it is rejected and never runs.
3. If it passes, it waits in a queue and the sender gets an immediate reply.
4. A Python service prepares the working folder, copying only changed files, and runs the command.
5. Output, timing and final status are saved in a database.

## Try it

```bash
cp .env.example .env
docker compose up --build -d

curl -X POST http://localhost:3000/api/runs \
  -H "content-type: application/json" \
  -d '{
    "agentId": "portfolio-agent",
    "command": "python -c \"print(42)\"",
    "workspaceRef": "demo-workspace",
    "policyYaml": "policy_id: default-terminal-sandbox\nnetwork:\n  allow: false\nfilesystem:\n  writable_paths:\n    - /workspace\nexecution:\n  max_seconds: 20\n  denied_commands:\n    - curl\n    - nc\n"
  }'

# Replace <runId> with the id returned above
curl http://localhost:3000/api/runs/<runId>
```

## Built with

Next.js, TypeScript, Python, FastAPI, Redis Streams, PostgreSQL and Docker Compose.

## What works and what doesn't

- Works: command checks, queue, background execution, saved events, recovery of jobs left halfway.
- It is not a secure sandbox. Commands run as normal processes inside the engine container. Do not run untrusted code with it.
- It contains no AI agent.
- Only the command checks of the policy are enforced. Network, folder and time settings are saved but not applied. The time limit is always 45 seconds.
- A job that keeps getting interrupted has no retry limit yet.

More: [technical details](docs/DETAILS.md).
