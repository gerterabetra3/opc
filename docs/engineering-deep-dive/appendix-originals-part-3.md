# 附录 Part 3：数据、测试、CI、评估原文

## A. `app/src/services/data/DataService.ts`

> 文件完整原文已在仓库中保留，建议结合章节 `03-data-consistency-and-sync.md` 精读。  
> 路径：`app/src/services/data/DataService.ts`

## B. `app/src/test/architecture.test.ts`

> 文件完整原文已在仓库中保留，建议结合章节 `04-quality-gates-and-anti-entropy.md` 精读。  
> 路径：`app/src/test/architecture.test.ts`

## C. `scripts/quality_check.sh`

```bash
#!/usr/bin/env bash

set -euo pipefail

SKIP_E2E=false

for arg in "$@"; do
  case "$arg" in
    --skip-e2e)
      SKIP_E2E=true
      ;;
    *)
      echo "Unknown option: $arg" >&2
      echo "Usage: ./scripts/quality_check.sh [--skip-e2e]" >&2
      exit 1
      ;;
  esac
done

echo "==> Running core AI-friendly checks"
npm run ai:check

if [ "$SKIP_E2E" = true ]; then
  echo "==> Skipping E2E checks"
  exit 0
fi

echo "==> Running E2E headless checks"
npm run test:e2e:headless
```

## D. `app/package.json`（完整）

```json
{
  "name": "opc-starter",
  "version": "1.0.0",
  "description": "一人公司启动器 - AI-Friendly React Boilerplate for Cursor, Qoder and other AI Coding Tools",
  "private": false,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "dev:test": "vite --mode test",
    "build": "tsc -b && vite build && rm -f dist/mockServiceWorker.js",
    "lint": "eslint . --fix",
    "lint:check": "eslint .",
    "format": "prettier --write \"src/**/*.{ts,tsx,js,jsx,json,css,md}\"",
    "format:check": "prettier --check \"src/**/*.{ts,tsx,js,jsx,json,css,md}\"",
    "type-check": "tsc --noEmit",
    "preview": "vite preview --host",
    "test": "vitest run",
    "test:tools": "vitest run src/lib/agent/tools",
    "coverage": "vitest run --coverage",
    "coverage:tools": "vitest run --coverage src/lib/agent/tools",
    "test:watch": "vitest",
    "test:e2e": "start-server-and-test dev:test http://localhost:5173 cypress:run",
    "test:e2e:headless": "start-server-and-test dev:test http://localhost:5173 cypress:run",
    "cypress:open": "cypress open",
    "cypress:run": "cypress run",
    "ai:check": "npm run lint:check && npm run format:check && npm run type-check && npm run coverage && npm run build",
    "prepare": "cd .. && husky app/.husky"
  }
}
```

## E. `.github/workflows/ci.yml`（完整）

```yml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  lint-and-type-check:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: app/package-lock.json
      
      - name: Install dependencies
        working-directory: app
        run: |
          npm ci --prefer-offline --no-audit --no-fund
          npm rebuild
      
      - name: Run ESLint
        working-directory: app
        run: |
          ls -la node_modules/.bin/eslint
          npm run lint
      
      - name: Run TypeScript type check
        working-directory: app
        run: npm run type-check
```

## F. `.github/workflows/pr-check.yml`（完整）

```yml
name: PR Check
on:
  pull_request:
    branches: [main, develop]
  push:
    branches: [main, develop]
```

## G. `.github/workflows/cypress-e2e.yml`（完整）

```yml
name: Cypress E2E Tests
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]
  workflow_dispatch:
```

## H. `docs/IHS.md`（完整）

```md
# IHS 仓库驾驭评测报告

- 生成时间: 2026-02-26 09:26:11 UTC
- 分析分支: `develop`
- 当前提交: `749ece0`
- IHS 总分: 77.1/100
- 仓库状态: 可控（好）
```

