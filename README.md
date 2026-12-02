# Pulse Eth Heartbeat

Multi-RPC uptime board for **Ethereum**.

When someone says “ETH is down,” this checks whether the **chain** is answering vs a **public gateway** flake.

Zero dependencies. Node 18+. Sibling of [pulse-heartbeat](https://github.com/ihelpmaybe/pulse-heartbeat) (PulseChain) and [pulse-bridge-heartbeat](https://github.com/ihelpmaybe/pulse-bridge-heartbeat) (OmniBridge).

## Verdicts

| Signal | Meaning |
|---|---|
| **UP** | ≥ half of probed RPCs return chain 1 + a block |
| **DEGRADED** | Chain answering, but most public gateways flaky |
| **DOWN** | No reachable RPC — or head stuck across reachable RPCs for ~3 minutes |

Chain uptime % counts **UP + DEGRADED** as alive. Explorer checks are a **side signal** only.

## Live

- GitHub Pages: https://ihelpmaybe.github.io/pulse-eth-heartbeat/
- Repo: https://github.com/ihelpmaybe/pulse-eth-heartbeat

Pages serve from `docs/` until an Actions deploy is enabled (`workflow` OAuth scope).

## Run locally

```bash
npm start
# → http://127.0.0.1:8789/
```

```bash
npm run probe
```

## Configure

- `config.json` — RPC + explorer endpoints
- `projects.json` — optional Projects menu (copy from `projects.example.json`)
