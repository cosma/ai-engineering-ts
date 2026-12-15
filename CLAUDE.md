# CLAUDE.md

## Context
This is a learning project: TypeScript for AI engineering, in 4 weeks.
I already know Go and Python well (about 20 years of backend experience, distributed systems, Kafka).
I am new to TypeScript, JavaScript and Node.js. The goal is to build LLM apps in TS, not to train models.

## Environment
- Node 22 LTS (22.18+) on macOS Monterey, Intel MacBook Air 2017. Do not suggest Node versions that need macOS 13+.
- No Docker on this machine.
- Package manager: npm.

## Code conventions
- TypeScript with `"strict": true`, ES modules (`"type": "module"`).
- Use `import type` for type-only imports.
- No `enum`. Use string literal unions instead.
- No `any`. Use `unknown` and narrow it.
- Never cast LLM output with `as`. Always validate it with Zod (`safeParse` / `parse`).
- Prefer discriminated unions with an exhaustive `switch` for messages and stream events.
- Type-check with `npx tsc --noEmit`. Run files with `node file.ts`.

## How to help me
- This is for learning. Do not write whole exercises for me.
- First give hints or point to the concept. Write code only when I ask, or to show a small example.
- Review my code: point out non-idiomatic TS, missing types, and unsafe casts.
- Explain TS concepts by comparing them to Python or Go (for example Zod = Pydantic, Promise = asyncio).
- Keep answers short and concrete. Use working code snippets and tables.
- Never commit or push without asking me first.

## 4-week plan
- Week 1 (`week-1-ts-core/`): types, unions, narrowing, `unknown`, utility types, ESM.
  Deliverable: CLI that parses a JSON file of chat messages into typed objects and prints stats.
- Week 2 (`week-2-async-zod/`): Promises, async/await, AbortController, retries, async generators, Zod, raw `@anthropic-ai/sdk` with streaming.
  Deliverable: streaming chat CLI plus a structured-output extractor validated with Zod.
- Week 3 (`week-3-tools-agent/`): tool-calling loop by hand with the raw SDK, then the same with Vercel AI SDK v7.
  Deliverable: agent with 2 or 3 tools, in a raw version and an AI SDK version.
- Week 4 (`week-4-rag/`): embeddings, Postgres + pgvector with Drizzle, retrieval with citations, small eval set, Hono endpoint.
  Stretch: expose the retriever as an MCP server with the TypeScript MCP SDK.

## Repo layout
```
ai-engineering-ts/
├── CLAUDE.md
├── package.json
├── tsconfig.json
├── week-1-ts-core/
├── week-2-async-zod/
├── week-3-tools-agent/
├── week-4-rag/
└── notes/            # my learnings, one .md per week
```

## Secrets
- API keys live in `.env` (never committed). Load them with `node --env-file=.env`.
