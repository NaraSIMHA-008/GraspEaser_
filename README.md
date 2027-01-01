# GraspEaser

An AI-powered learning simplification platform built as a Turborepo monorepo. It takes dense learning material (text, URLs, documents, images, and videos) and turns it into simplified summaries, key concepts, and interactive follow-up Q&A using Retrieval-Augmented Generation (RAG) and LLMs.

Live app: https://grasp-easer.vercel.app

## Monorepo Structure

### Apps
- `apps/frontend` - Next.js 15, React 19, Tailwind CSS, Jotai, Framer Motion
- `apps/backend` - Node.js, Express, TypeScript, Prisma, LangChain (`@langchain/google-genai`), Puppeteer
- `apps/docs` - Next.js documentation app

### Packages
- `packages/common` - shared utilities and types
- `packages/ui` - shared UI component library
- `packages/eslint-config` - shared ESLint configuration
- `packages/typescript-config` - shared `tsconfig.json` bases

## Getting Started

Requires Node.js >= 18 and `npm@10.5.0`.

```sh
npm install
npm run dev      # run all apps in development mode
npm run build    # build all apps and packages
npm run lint     # lint the workspace
npm run format   # format .ts, .tsx, and .md files with Prettier
npm run db       # start PostgreSQL via tools/run_postgres.sh
```
