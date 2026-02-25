# my-hono-api

Hono API project with automated dev/main branch setup.

## Quick Start

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Run tests
npm test

# Build for production
npm run build
```

## API Endpoints

- `GET /` - Welcome message
- `GET /health` - Health check
- `GET /api/users` - User list (example)

## Tech Stack

- [Hono](https://hono.dev/) - Ultrafast web framework
- TypeScript
- Vitest for testing

## Deployment Options

This app can run on:
- Cloudflare Workers
- Vercel
- AWS Lambda
- Node.js servers
- Deno Deploy
- Bun

## Branch Strategy

- **dev** (default) - Active development
- **main** - Production/stable releases
