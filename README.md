# Twiggy Genie

AI-powered food ordering assistant built on the Model Context Protocol (MCP), combining a Twiggy Commerce API, a remote Streamable HTTP MCP server (`/mcp`), and the Genie web agent[cite: 2].

- **Repository:** `https://github.com/AashiGupta823/twiggy-genie`[cite: 2]
- **Dataset:** `twiggy_genie_v1/` (120 restaurants, 3,000 dishes, 40 sample intents, and prompt-injection test cases)[cite: 2]

## Architecture Overview

- **Twiggy Commerce API (`backend/src/api`)**: Auth, user profiles (address, diet, allergens, budget), restaurant/menu search with ETA calculation, carts, orders, and `POST /api/eval/token`.
- **Order Lifecycle Simulator (`backend/src/simulator`)**: Drives `PLACED -> ACCEPTED -> PREPARING -> OUT_FOR_DELIVERY -> DELIVERED` and blocks orders from closed restaurants.
- **Twiggy MCP Server (`backend/src/mcp`)**: Streamable HTTP endpoint at `/mcp` with per-user Bearer token auth and typed schemas for:
  `search_restaurants`, `get_menu`, `add_to_cart`, `view_cart`, `preview_order`, `place_order`, `track_order`, `cancel_order`.
- **Genie Web App (`web/`)**: Streaming chat, visible tool-call trace, and live cart panel.
- **Evaluation Harness (`evals/`)**: End-to-end runner for 25+ sample intents writing results to `evals/results.json`[cite: 3].

See [ARCHITECTURE.md](./ARCHITECTURE.md) for confirmation-ID enforcement, code-level guardrails, prompt-injection defense, and ask-vs-act logic[cite: 3].

## Repository Structure

```text
twiggy-genie/
├── twiggy_genie_v1/
├── backend/
│   ├── .env.example
│   └── src/
│       ├── api/
│       ├── db/
│       ├── mcp/
│       └── simulator/
├── web/
├── evals/
│   └── results.json
├── ARCHITECTURE.md
└── README.md