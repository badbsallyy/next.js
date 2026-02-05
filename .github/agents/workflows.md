# Next.js Development Workflows

This document outlines practical workflows for developing, testing, and maintaining Next.js applications and contributing to the Next.js framework itself.

## Table of Contents
- [Development Workflows](#development-workflows)
- [Testing Workflows](#testing-workflows)
- [Build and Deployment Workflows](#build-and-deployment-workflows)
- [Debugging Workflows](#debugging-workflows)
- [Contributing Workflows](#contributing-workflows)
- [Maintenance Workflows](#maintenance-workflows)

## Development Workflows

### Starting a New Next.js Project

#### Using create-next-app
```bash
# With pnpm (recommended)
pnpm create next-app@latest my-app

# Interactive prompts will ask:
# - TypeScript? Yes
# - ESLint? Yes
# - Tailwind CSS? Yes
# - src/ directory? Yes (recommended)
# - App Router? Yes (recommended)
# - Import alias? @/* (recommended)

cd my-app
pnpm dev
```

#### Manual Setup
```bash
# Create directory
mkdir my-app && cd my-app

# Initialize package.json
pnpm init

# Install Next.js
pnpm add next@latest react@latest react-dom@latest

# Add scripts to package.json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint"
  }
}

# Create app directory
mkdir -p app
echo 'export default function Page() { return <h1>Hello World</h1> }' > app/page.tsx

# Start development
pnpm dev
```

### Feature Development Workflow

#### 1. Planning Phase
```
Task: Add user authentication

Steps:
1. Define requirements
   - Login/Register forms
   - Session management
   - Protected routes
   - User profile

2. Choose technologies
   - NextAuth.js for authentication
   - Prisma for database
   - Zod for validation
   - Tailwind for styling

3. Plan file structure
   app/
     (auth)/
       login/page.tsx
       register/page.tsx
     (protected)/
       dashboard/page.tsx
       profile/page.tsx
   lib/
     auth.ts
     db.ts
```

#### 2. Implementation Phase
```bash
# Step 1: Install dependencies
pnpm add next-auth@beta @auth/prisma-adapter prisma zod bcryptjs
pnpm add -D @types/bcryptjs

# Step 2: Set up database
pnpx prisma init
# Edit schema.prisma
pnpx prisma migrate dev --name init

# Step 3: Configure NextAuth
# Create auth.ts
# Create middleware.ts

# Step 4: Build UI components
# Create login/register pages
# Create protected routes

# Step 5: Test locally
pnpm dev
# Manual testing in browser
```

#### 3. Testing Phase
```bash
# Write unit tests
mkdir -p __tests__/auth
# Create auth.test.ts

# Write integration tests
mkdir -p test/integration/auth
# Create login.test.ts

# Run tests
pnpm test

# E2E tests
pnpm test:e2e
```

#### 4. Review Phase
```bash
# Self-review
git diff

# Lint and format
pnpm lint --fix
pnpm prettier --write .

# Type check
pnpm tsc --noEmit

# Build test
pnpm build
```

### Rapid Prototyping Workflow

For quick experimentation:

```bash
# 1. Start dev server with watch
pnpm dev

# 2. Make changes - see instant updates
# Edit app/page.tsx
# Save file
# Browser auto-refreshes (Fast Refresh)

# 3. Add features iteratively
# Add a component
# Add an API route
# Add database calls
# See results immediately

# 4. No build step needed during development
# Compilation happens on-demand
# Only compile what you visit
```

### Local Development with External Database

```bash
# Development environment
# .env.local
DATABASE_URL="postgresql://localhost:5432/mydb_dev"
NEXTAUTH_SECRET="dev-secret-key"
NEXTAUTH_URL="http://localhost:3000"

# Start database (Docker)
docker run -d \
  -e POSTGRES_PASSWORD=password \
  -p 5432:5432 \
  postgres:16

# Run migrations
pnpx prisma migrate dev

# Start app
pnpm dev
```

## Testing Workflows

### Unit Testing Workflow

```bash
# File: components/Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react'
import { Button } from './Button'

describe('Button', () => {
  it('calls onClick when clicked', () => {
    const handleClick = jest.fn()
    render(<Button onClick={handleClick}>Click me</Button>)
    
    fireEvent.click(screen.getByText('Click me'))
    expect(handleClick).toHaveBeenCalledTimes(1)
  })
})

# Run single test file
pnpm test Button.test.tsx

# Run in watch mode
pnpm test --watch

# Run with coverage
pnpm test --coverage
```

### Integration Testing Workflow

```bash
# File: app/api/users/route.test.ts
import { GET, POST } from './route'

describe('Users API', () => {
  it('lists users', async () => {
    const response = await GET(new Request('http://localhost/api/users'))
    const data = await response.json()
    
    expect(response.status).toBe(200)
    expect(Array.isArray(data)).toBe(true)
  })
  
  it('creates user', async () => {
    const response = await POST(
      new Request('http://localhost/api/users', {
        method: 'POST',
        body: JSON.stringify({ name: 'Test', email: 'test@example.com' })
      })
    )
    
    expect(response.status).toBe(201)
  })
})

# Run integration tests
pnpm test:integration
```

### E2E Testing Workflow (Playwright)

```bash
# Install Playwright
pnpm create playwright

# File: tests/e2e/auth.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Authentication', () => {
  test('user can log in', async ({ page }) => {
    await page.goto('http://localhost:3000/login')
    
    await page.fill('input[name="email"]', 'user@example.com')
    await page.fill('input[name="password"]', 'password123')
    await page.click('button[type="submit"]')
    
    await expect(page).toHaveURL('http://localhost:3000/dashboard')
  })
})

# Run E2E tests
pnpm exec playwright test

# Run with UI
pnpm exec playwright test --ui

# Debug mode
pnpm exec playwright test --debug
```

### Testing Against Production Build

```bash
# Build for production
pnpm build

# Start production server
pnpm start &

# Run tests against production
NEXT_PUBLIC_API_URL=http://localhost:3000 pnpm test:e2e

# Kill production server
kill %1
```

### Continuous Testing During Development

```bash
# Terminal 1: Watch build (for library changes)
pnpm --filter=next dev

# Terminal 2: Watch tests
pnpm test --watch

# Make changes, see test results immediately
```

## Build and Deployment Workflows

### Local Production Build Workflow

```bash
# 1. Clean previous builds
rm -rf .next

# 2. Set environment variables
# Create .env.production
DATABASE_URL="postgresql://..."
NEXTAUTH_SECRET="..."
NEXTAUTH_URL="https://yourapp.com"

# 3. Build
pnpm build

# 4. Analyze build
# Check output
# .next/static/ - Static assets
# .next/server/ - Server code

# 5. Test production build locally
pnpm start

# 6. Verify in browser
# Check performance (Lighthouse)
# Test all features
```

### Deployment Workflow (Vercel)

```bash
# Install Vercel CLI
pnpm install -g vercel

# Login
vercel login

# Link project (first time)
vercel link

# Set environment variables
vercel env add DATABASE_URL
vercel env add NEXTAUTH_SECRET

# Deploy to preview
vercel

# Test preview deployment
# Visit URL provided

# Deploy to production
vercel --prod

# Rollback if needed
vercel rollback
```

### Docker Deployment Workflow

```bash
# 1. Configure standalone output
# next.config.js
module.exports = {
  output: 'standalone',
}

# 2. Build Docker image
docker build -t my-next-app .

# 3. Run container locally
docker run -p 3000:3000 \
  -e DATABASE_URL="..." \
  -e NEXTAUTH_SECRET="..." \
  my-next-app

# 4. Test
curl http://localhost:3000

# 5. Push to registry
docker tag my-next-app registry.example.com/my-next-app
docker push registry.example.com/my-next-app

# 6. Deploy to production
# Use your orchestration tool (K8s, ECS, etc.)
```

### CI/CD Workflow (GitHub Actions)

```yaml
# .github/workflows/ci.yml
name: CI

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v2
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'pnpm'
      
      - name: Install dependencies
        run: pnpm install --frozen-lockfile
      
      - name: Run linter
        run: pnpm lint
      
      - name: Run type check
        run: pnpm tsc --noEmit
      
      - name: Run tests
        run: pnpm test
      
      - name: Build
        run: pnpm build
      
      - name: E2E tests
        run: pnpm test:e2e

  deploy:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
```

## Debugging Workflows

### Client-Side Debugging

```bash
# 1. Enable source maps (default in dev)
# next.config.js
module.exports = {
  productionBrowserSourceMaps: true, // For production debugging
}

# 2. Use React DevTools
# Install browser extension
# Inspect component tree
# Check props and state

# 3. Use Next.js DevTools (experimental)
# Install browser extension
# View route information
# Inspect cache

# 4. Browser DevTools
# Network tab - API calls
# Console - Log messages
# Sources - Set breakpoints
# Performance - Profiling
```

### Server-Side Debugging

```bash
# 1. Enable debug logging
DEBUG=next:* pnpm dev

# 2. Use Node.js debugger
node --inspect node_modules/.bin/next dev

# Open chrome://inspect
# Set breakpoints in server code

# 3. Log in Server Components
export default async function Page() {
  console.log('Server log - check terminal')
  const data = await fetchData()
  return <div>{data}</div>
}

# 4. Use debugging tools
# VS Code debugger
# WebStorm debugger
```

### Performance Debugging

```bash
# 1. Lighthouse audit
# Open DevTools > Lighthouse
# Run audit
# Check metrics:
#   - First Contentful Paint
#   - Largest Contentful Paint
#   - Cumulative Layout Shift
#   - Time to Interactive

# 2. Bundle analysis
pnpm add -D @next/bundle-analyzer

# next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
})

module.exports = withBundleAnalyzer({
  // config
})

# Run analysis
ANALYZE=true pnpm build

# 3. React Profiler
# Wrap component in Profiler
import { Profiler } from 'react'

<Profiler id="MyComponent" onRender={callback}>
  <MyComponent />
</Profiler>

# 4. Next.js Speed Insights (Vercel)
# Automatic on Vercel
# View in dashboard
```

### Database Query Debugging

```bash
# 1. Enable Prisma query logging
# schema.prisma
datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

generator client {
  provider = "prisma-client-js"
  log      = ["query", "info", "warn", "error"]
}

# 2. Log slow queries
const db = new PrismaClient({
  log: [
    {
      emit: 'event',
      level: 'query',
    },
  ],
})

db.$on('query', (e) => {
  if (e.duration > 100) {
    console.log(`Slow query (${e.duration}ms): ${e.query}`)
  }
})

# 3. Use EXPLAIN
const result = await db.$queryRaw`
  EXPLAIN ANALYZE
  SELECT * FROM users WHERE email = 'user@example.com'
`
```

## Contributing Workflows

### Contributing to Next.js Framework

#### Setup Repository

```bash
# 1. Fork repository on GitHub

# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/next.js.git
cd next.js

# 3. Add upstream remote
git remote add upstream https://github.com/vercel/next.js.git

# 4. Install dependencies
pnpm install

# 5. Build packages
pnpm build
```

#### Making Changes

```bash
# 1. Create feature branch
git checkout -b feat/my-feature

# 2. Make changes
# Edit files in packages/next/src/

# 3. Rebuild
pnpm build
# Or watch mode for faster iteration
pnpm --filter=next dev

# 4. Write tests
# Create test in test/e2e/my-feature/
pnpm new-test --args true my-feature e2e

# 5. Run tests
pnpm test-dev-turbo test/e2e/my-feature

# 6. Lint and format
pnpm lint-fix
pnpm prettier-fix

# 7. Commit changes
git add .
git commit -m "feat: add my feature"

# 8. Push to fork
git push origin feat/my-feature

# 9. Create Pull Request on GitHub
```

#### Keeping Fork Updated

```bash
# Fetch upstream changes
git fetch upstream

# Merge upstream main
git checkout main
git merge upstream/main

# Push to your fork
git push origin main

# Rebase feature branch
git checkout feat/my-feature
git rebase main

# Force push if already pushed
git push --force-with-lease origin feat/my-feature
```

#### Responding to Review Feedback

```bash
# Make requested changes
# Edit files

# Rebuild and test
pnpm build
pnpm test-dev-turbo test/e2e/my-feature

# Commit changes
git add .
git commit -m "fix: address review feedback"

# Push
git push origin feat/my-feature

# PR automatically updates
```

## Maintenance Workflows

### Updating Dependencies

```bash
# Check for updates
pnpm outdated

# Update all dependencies
pnpm update

# Update specific package
pnpm update next@latest

# Update Next.js major version
pnpm add next@latest react@latest react-dom@latest

# Test after update
pnpm build
pnpm test
```

### Database Migration Workflow

```bash
# 1. Edit schema
# Edit prisma/schema.prisma

# 2. Create migration
pnpx prisma migrate dev --name add_user_role

# 3. Review migration SQL
# Check prisma/migrations/*/migration.sql

# 4. Apply to development
# Already applied by migrate dev

# 5. Test application
pnpm dev
# Test affected features

# 6. Commit migration
git add prisma/migrations
git commit -m "db: add user role column"

# 7. Deploy to production
# CI/CD runs: prisma migrate deploy
```

### Monitoring and Alerting Workflow

```bash
# 1. Set up error tracking
pnpm add @sentry/nextjs

# sentry.client.config.ts
import * as Sentry from "@sentry/nextjs"

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.1,
})

# 2. Set up logging
pnpm add winston

# lib/logger.ts
import winston from 'winston'

export const logger = winston.createLogger({
  level: 'info',
  format: winston.format.json(),
  transports: [
    new winston.transports.File({ filename: 'error.log', level: 'error' }),
    new winston.transports.File({ filename: 'combined.log' }),
  ],
})

# 3. Add health check endpoint
# app/api/health/route.ts
export async function GET() {
  // Check database
  // Check external services
  return Response.json({ status: 'healthy' })
}

# 4. Set up uptime monitoring
# Use service like UptimeRobot, Pingdom
# Monitor /api/health endpoint
```

### Performance Monitoring Workflow

```bash
# 1. Enable Speed Insights (Vercel)
pnpm add @vercel/speed-insights

# app/layout.tsx
import { SpeedInsights } from "@vercel/speed-insights/next"

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <SpeedInsights />
      </body>
    </html>
  )
}

# 2. Enable Web Vitals reporting
# app/layout.tsx
import { Analytics } from '@vercel/analytics/react'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  )
}

# 3. Custom performance tracking
# app/layout.tsx
'use client'

export function reportWebVitals(metric) {
  console.log(metric)
  // Send to analytics service
}

# 4. Review metrics
# Check Vercel dashboard
# Identify slow pages
# Optimize as needed
```

### Backup and Recovery Workflow

```bash
# 1. Automated database backups
# Set up with your database provider
# Or use cron job:
0 2 * * * pg_dump $DATABASE_URL > backup-$(date +\%Y\%m\%d).sql

# 2. Code backup
# Git is your backup
# Ensure all code is committed
git status

# 3. Environment variables backup
# Store securely (1Password, Vault, etc.)
# Document all required variables

# 4. Test restoration
# Create test environment
# Restore backup
# Verify functionality

# 5. Disaster recovery plan
# Document steps to restore
# Test recovery process
# Keep offline copy of critical docs
```

### Code Review Workflow

```bash
# As Reviewer:

# 1. Check out PR branch
gh pr checkout 123

# 2. Read description
# Understand what changed and why

# 3. Review code
# Check logic
# Look for bugs
# Verify tests
# Check performance

# 4. Run locally
pnpm install
pnpm build
pnpm dev

# 5. Test manually
# Try the feature
# Test edge cases

# 6. Leave feedback
# Be constructive
# Explain suggestions
# Approve or request changes

# As Author:

# 1. Read feedback
# Understand concerns

# 2. Discuss if unclear
# Ask questions
# Explain decisions

# 3. Make changes
# Address feedback
# Commit changes

# 4. Re-request review
# Notify reviewer
```

## Quick Reference

### Essential Commands

```bash
# Development
pnpm dev              # Start dev server
pnpm build            # Production build
pnpm start            # Start production server
pnpm lint             # Run linter
pnpm test             # Run tests

# Next.js Framework Development
pnpm --filter=next build          # Build Next.js package
pnpm --filter=next dev            # Watch mode
pnpm test-dev-turbo <test>        # Run specific test
pnpm new-test                     # Generate test scaffold

# Git
git status                        # Check changes
git diff                          # View diff
git add .                         # Stage changes
git commit -m "message"           # Commit
git push                          # Push changes

# Database (Prisma)
pnpx prisma studio                # GUI for database
pnpx prisma migrate dev           # Run migrations
pnpx prisma generate              # Generate client
```

### Troubleshooting Quick Fixes

```bash
# Clear cache
rm -rf .next node_modules
pnpm install
pnpm build

# Reset database
pnpx prisma migrate reset

# Fix lint errors
pnpm lint-fix
pnpm prettier-fix

# Check types
pnpm tsc --noEmit

# Update dependencies
pnpm update
```

## Summary

These workflows cover the most common scenarios in Next.js development. Adapt them to your specific needs and team practices. Remember:

1. **Automate** repetitive tasks
2. **Test** thoroughly at all levels
3. **Document** your processes
4. **Monitor** production continuously
5. **Iterate** and improve your workflows

Happy coding! 🚀
