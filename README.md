# OpsBoard CI/CD Starter

This is the starting React + TypeScript + Vite application for the Project Dawn CI/CD task.

## Requirements
- Node.js LTS (Node 20+ recommended)
- npm and Git
- GitHub account

## Install and run
```bash
npm install
npm run dev
```

## Existing quality checks
```bash
npm run lint
npm run typecheck
npm test
npm run build
```

## Project structure
- `src/App.tsx` — dashboard UI and interactions
- `src/App.test.tsx` — component tests
- `src/data.ts` — sample dashboard data
- `src/types.ts` — TypeScript data models
- `eslint.config.js` — ESLint configuration
- `vite.config.ts` — Vite and Vitest configuration

## CI/CD task boundary
There is intentionally no `.github/workflows` directory. Your recorded task is to inspect this existing app, compare CI architectures, implement GitHub Actions, test failure handling, optimize performance, and verify the resulting pipeline.

Run `npm install` first; it generates `package-lock.json`. Commit that lockfile before configuring CI so the workflow can use reproducible `npm ci` installs.

Do not commit secrets or personal information. Only claim live deployment if you configure and verify a real deployment target. Otherwise document the verified build artifact output.
