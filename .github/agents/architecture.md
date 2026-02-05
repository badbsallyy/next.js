# Next.js Repository Architecture Guide

This document provides a deep dive into the Next.js repository architecture, explaining how the framework is built and organized internally.

## Repository Overview

The Next.js repository is a **monorepo** managed with **Turborepo** and **pnpm workspaces**, containing multiple packages that together form the Next.js ecosystem.

```
next.js/
├── packages/           # Published npm packages
├── turbopack/          # Next-generation bundler (Rust)
├── crates/             # Rust crates for Next.js SWC bindings
├── test/               # Comprehensive test suites
├── examples/           # Example applications
├── docs/               # Documentation source (MDX files)
├── scripts/            # Build and maintenance scripts
└── contributing/       # Contribution guidelines
```

## Core Package: `packages/next`

This is the heart of Next.js - the package published as `next` on npm.

### Directory Structure

```
packages/next/
├── src/                # Source code (TypeScript)
│   ├── api/            # Public API exports (next/*, next/server, etc.)
│   ├── build/          # Build-time tooling
│   ├── cli/            # CLI commands (dev, build, start, etc.)
│   ├── client/         # Client-side runtime
│   ├── server/         # Server-side runtime
│   ├── shared/         # Shared utilities
│   ├── lib/            # Core libraries
│   ├── telemetry/      # Usage telemetry
│   └── types.ts        # Core type definitions
├── dist/               # Compiled output (mirrors src/ structure)
├── types/              # TypeScript type definitions for users
├── bundles/            # Bundled client-side code
├── compiled/           # Pre-compiled dependencies
└── package.json
```

### Key Entry Points

#### Development Server
```
CLI → src/cli/next-dev.ts
  ↓
  src/server/dev/next-dev-server.ts
    - Hot Module Replacement (HMR)
    - Fast Refresh
    - On-demand compilation
```

#### Production Server
```
CLI → src/cli/next-start.ts
  ↓
  src/server/next-server.ts
    - Serve pre-built pages
    - Handle API routes
    - Static file serving
```

#### Build Process
```
CLI → src/cli/next-build.ts
  ↓
  src/build/index.ts
    - Analyze pages and routes
    - Compile with webpack/turbopack
    - Generate static HTML
    - Optimize assets
    - Create manifest files
```

## Server Architecture

### Server Components

Location: `packages/next/src/server/app-render/`

The Server Components implementation is one of the most complex parts of Next.js:

```typescript
// Rendering pipeline for App Router
1. Route Handler (src/server/base-server.ts)
   ↓
2. App Render (src/server/app-render/app-render.tsx)
   - Parse route segments
   - Load layouts and pages
   - Execute Server Components
   ↓
3. React Server Components Renderer
   - Serialize component tree
   - Stream HTML to client
   ↓
4. Client Hydration
   - Load Client Components
   - Hydrate interactive elements
```

Key files:
- `app-render.tsx` - Main rendering logic
- `create-server-components-renderer.tsx` - RSC renderer setup
- `action-handler.ts` - Server Actions implementation
- `use-cache-wrapper.ts` - Caching implementation

### Router Server

Location: `packages/next/src/server/lib/router-server.ts`

Handles routing and middleware:

```typescript
Request Flow:
1. Incoming HTTP Request
   ↓
2. Middleware Execution (if configured)
   ↓
3. Route Matching
   - Check static routes
   - Match dynamic routes
   - Handle catch-all routes
   ↓
4. Route Handler Execution
   - API Routes
   - Page Rendering
   - Static File Serving
   ↓
5. Response
```

### Caching System

Location: `packages/next/src/server/lib/incremental-cache/`

Next.js has a sophisticated multi-layer caching system:

```typescript
// Cache hierarchy
┌─────────────────────────────────────┐
│  Request Memoization (React)        │  ← Dedupes requests within render
├─────────────────────────────────────┤
│  Data Cache (fetch cache)           │  ← Persists fetch responses
├─────────────────────────────────────┤
│  Full Route Cache                   │  ← Caches rendered pages
├─────────────────────────────────────┤
│  Router Cache (client)              │  ← Browser-side navigation cache
└─────────────────────────────────────┘
```

Key files:
- `index.ts` - Cache manager
- `fetch-cache.ts` - Fetch cache implementation
- `file-system-cache.ts` - Filesystem-based cache
- `revalidate.ts` - Cache revalidation logic

## Client Architecture

### Client Runtime

Location: `packages/next/src/client/`

The client-side code that runs in the browser:

```
packages/next/src/client/
├── index.tsx               # Main entry point
├── app-index.tsx           # App Router client entry
├── page-loader.ts          # Dynamic page loading
├── route-loader.ts         # Route prefetching
├── components/
│   ├── app-router.tsx      # App Router client component
│   ├── layout-router.tsx   # Layout routing logic
│   ├── error-boundary.tsx  # Error handling
│   └── react-dev-overlay/  # Development error overlay
└── link.tsx                # Link component implementation
```

### Client-Side Navigation

```typescript
Navigation Flow:
1. User clicks <Link> or calls router.push()
   ↓
2. Check Router Cache
   - Hit: Render immediately
   - Miss: Fetch from server
   ↓
3. Prefetch (on hover/intersection)
   - Load page data
   - Warm up cache
   ↓
4. Transition
   - Update URL
   - Render new component
   - No full page reload
```

### Fast Refresh

Location: `packages/next/src/client/components/react-dev-overlay/`

Hot Module Replacement implementation:

```typescript
File Change → Webpack/Turbopack HMR
  ↓
Browser receives update
  ↓
React Fast Refresh
  - Preserve component state
  - Re-render changed components
  ↓
Error overlay (if errors occur)
```

## Build System

### Webpack Configuration

Location: `packages/next/src/build/webpack-config.ts`

Next.js uses a sophisticated webpack setup:

```typescript
Webpack Build Pipeline:
1. Entry Points
   - _app (Pages Router) / layout (App Router)
   - Each page
   - Middleware
   ↓
2. Loaders
   - next-babel-loader (JS/TS transpilation)
   - next-swc-loader (Rust-based transpilation)
   - css-loader, postcss-loader (CSS)
   - next-image-loader (Image optimization)
   ↓
3. Plugins
   - ReactLoadablePlugin (code splitting)
   - BuildManifestPlugin (asset manifest)
   - PagesManifestPlugin (routing manifest)
   - DropClientPage (remove server-only code)
   ↓
4. Output
   - Chunked JavaScript bundles
   - CSS files
   - Source maps
   - Manifests
```

### Turbopack Integration

Location: `packages/next/src/build/turbopack/`

Turbopack is the next-generation bundler (currently in beta):

```
Turbopack Architecture:
┌─────────────────────────────────────┐
│  Turbopack Core (Rust)              │
│  - Incremental computation          │
│  - Persistent caching               │
│  - Parallel processing              │
└─────────────────────────────────────┘
          ↓
┌─────────────────────────────────────┐
│  Next.js Turbopack Integration      │
│  - Route discovery                  │
│  - Asset optimization               │
│  - Module resolution                │
└─────────────────────────────────────┘
          ↓
┌─────────────────────────────────────┐
│  Development Server                 │
│  - Ultra-fast HMR                   │
│  - Lazy compilation                 │
└─────────────────────────────────────┘
```

## Compiler (SWC)

### SWC Integration

Location: `packages/next-swc/`

Next.js uses SWC (Speedy Web Compiler) written in Rust:

```
SWC Compilation Pipeline:
1. Parse
   - TypeScript → AST
   - JSX → AST
   ↓
2. Transform
   - Remove TypeScript types
   - Convert JSX to JS
   - Apply Next.js transforms
     * styled-jsx
     * next/image optimization
     * modularizeImports
     * Emotion/Styled Components
   ↓
3. Minify (production)
   - Terser-compatible minification
   - Dead code elimination
   ↓
4. Output
   - JavaScript
   - Source maps
```

Key transforms:
- `packages/next-swc/crates/core/src/next_dynamic.rs` - Dynamic imports
- `packages/next-swc/crates/core/src/server_actions.rs` - Server Actions
- `packages/next-swc/crates/core/src/styled_jsx.rs` - styled-jsx

### Rust Crates

Location: `crates/`

```
crates/
├── next-api/              # Next.js API for Rust
├── next-core/             # Core Next.js logic in Rust
├── next-transform-font/   # Font optimization
├── next-transform-dynamic/ # Dynamic import transform
└── next-transform-strip-page-exports/ # Remove page exports
```

## Routing System

### App Router Implementation

Location: `packages/next/src/lib/metadata/`

The App Router introduces a file-based routing system with layouts:

```typescript
File System → Route Structure
app/
  layout.tsx              # Root layout
  page.tsx                # / route
  about/
    layout.tsx            # About layout
    page.tsx              # /about route
  blog/
    [slug]/
      page.tsx            # /blog/:slug route

Becomes:

Route Tree:
├─ / (root layout)
│  ├─ / (page)
│  ├─ /about (layout)
│  │  └─ /about (page)
│  └─ /blog
│     └─ /blog/:slug (page)
```

### Metadata Generation

Location: `packages/next/src/lib/metadata/`

SEO metadata is generated during rendering:

```typescript
Metadata Resolution:
1. Static metadata export
   ↓
2. Dynamic generateMetadata function
   ↓
3. Merge with parent metadata
   ↓
4. Generate HTML tags
   - <title>
   - <meta> tags
   - Open Graph tags
   - Twitter cards
   - JSON-LD
```

## API Routes and Route Handlers

### Route Handler Architecture

Location: `packages/next/src/server/future/route-modules/app-route/`

```typescript
Request Handling:
1. HTTP Request
   ↓
2. Route Module Resolution
   - Match URL to route handler
   ↓
3. Execute Handler (GET, POST, etc.)
   - Access request data
   - Run business logic
   - Query database
   ↓
4. Generate Response
   - JSON, HTML, Stream, etc.
   ↓
5. Send Response
```

## Image Optimization

Location: `packages/next/src/server/image-optimizer.ts`

Next.js optimizes images on-demand:

```typescript
Image Optimization Flow:
1. <Image> component renders
   - Generates srcset
   - Adds placeholder
   ↓
2. Browser requests image
   - /_next/image?url=...&w=...&q=...
   ↓
3. Image Optimizer
   - Check cache
   - Load source image
   - Resize and optimize
   - Convert format (WebP, AVIF)
   - Cache result
   ↓
4. Serve optimized image
```

## Font Optimization

Location: `packages/font/`

```typescript
Font Loading Strategy:
1. Import font in code
   import { Inter } from 'next/font/google'
   ↓
2. Build time
   - Download font files
   - Generate font-face CSS
   - Subset fonts (remove unused characters)
   - Add preload links
   ↓
3. Runtime
   - Inline critical CSS
   - Preload font files
   - Apply font with className
   - Zero layout shift
```

## Development Tools

### Next.js DevTools

Location: `packages/next/src/next-devtools/`

Browser extension for debugging:
- Component tree inspector
- Cache visualization
- Performance profiling
- Network request tracking

### Error Overlay

Location: `packages/next/src/client/components/react-dev-overlay/`

Development error UI:
- Source-mapped stack traces
- Code frames with syntax highlighting
- Suggested fixes
- Related errors grouping

## Testing Infrastructure

### Test Organization

```
test/
├── unit/                  # Fast unit tests (Jest)
│   ├── *.test.ts
│   └── *.test.tsx
├── integration/           # Integration tests
│   └── */test/index.test.ts
├── development/           # Dev server tests
│   └── */test/index.test.ts
├── production/            # Production build tests
│   └── */test/index.test.ts
└── e2e/                   # End-to-end tests (Playwright)
    └── */test/index.test.ts
```

### Test Utilities

Location: `test/lib/next-test-utils.ts`

Common utilities:
- `nextTestSetup()` - Create test app
- `retry()` - Retry async operations
- `check()` - Wait for condition (deprecated)
- `fetchViaHTTP()` - Make HTTP requests
- `findPort()` - Find available port

## Monorepo Management

### Turborepo Configuration

```json
// turbo.json
{
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**"]
    },
    "test": {
      "dependsOn": ["build"],
      "outputs": []
    }
  }
}
```

### Workspace Dependencies

```json
// package.json
{
  "workspaces": [
    "packages/*",
    "examples/*"
  ]
}
```

## Build Output Structure

After running `next build`, the output is:

```
.next/
├── cache/                 # Build cache
├── server/                # Server-side code
│   ├── app/               # App Router pages
│   ├── pages/             # Pages Router pages
│   └── chunks/            # Shared chunks
├── static/                # Static assets
│   ├── chunks/            # JavaScript chunks
│   ├── css/               # CSS files
│   ├── media/             # Images, fonts
│   └── [buildId]/         # Build-specific assets
├── BUILD_ID               # Unique build identifier
├── routes-manifest.json   # Route information
└── prerender-manifest.json # Static page list
```

## Performance Optimizations

### Code Splitting Strategy

```typescript
Automatic Code Splitting:
1. Each page is a separate chunk
2. Shared code extracted to shared chunks
3. Dynamic imports create separate chunks
4. React Server Components are server-only

Chunk Types:
- main.js - React runtime
- framework.js - Next.js runtime
- [page].js - Page-specific code
- [id].js - Shared chunks
```

### Prefetching Strategy

```typescript
Link Prefetching:
1. Production only
2. On hover or intersection
3. Prefetch page data (JSON)
4. Prefetch JavaScript chunks
5. Warm up Router Cache

Configurable:
<Link href="/about" prefetch={false}>
```

## Security Features

### Built-in Security

- **CSRF Protection**: Automatic for Server Actions
- **XSS Prevention**: React's built-in escaping
- **HTTP Headers**: Configurable security headers
- **Content Security Policy**: CSP support
- **HTTPS**: Required in production (Vercel)

### Environment Variables

```typescript
// Server-only (not exposed to browser)
DATABASE_URL
API_SECRET

// Client-accessible (NEXT_PUBLIC_ prefix)
NEXT_PUBLIC_API_URL
NEXT_PUBLIC_ANALYTICS_ID
```

## Deployment Architecture

### Serverless Deployment (Vercel)

```
Build Output:
1. Static files → CDN
2. API Routes → Serverless Functions
3. Pages → Serverless Functions (SSR) or Static (SSG)
4. Middleware → Edge Functions

Request Routing:
CDN → Edge Middleware → Origin (Serverless/Static)
```

### Docker Deployment

```dockerfile
# Standalone output mode
// next.config.js
module.exports = {
  output: 'standalone'
}

# Produces self-contained Node.js server
.next/standalone/server.js
```

## Contributing to Next.js

### Development Setup

```bash
# Clone repository
git clone https://github.com/vercel/next.js.git
cd next.js

# Install dependencies
pnpm install

# Build packages
pnpm build

# Run tests
pnpm test
```

### Making Changes

1. **Find the right package**: Most changes go in `packages/next/src/`
2. **Follow patterns**: Look at similar implementations
3. **Write tests**: Add tests in `test/` directory
4. **Build and test**: `pnpm build && pnpm test`
5. **Create PR**: Follow contribution guidelines

## Internal APIs (Not for Public Use)

### Build Manifest

```typescript
// .next/build-manifest.json
{
  "pages": {
    "/": ["static/chunks/pages/index-[hash].js"],
    "/about": ["static/chunks/pages/about-[hash].js"]
  }
}
```

### Routes Manifest

```typescript
// .next/routes-manifest.json
{
  "version": 3,
  "pages404": true,
  "basePath": "",
  "redirects": [],
  "rewrites": [],
  "headers": []
}
```

## Architecture Decisions

### Why React Server Components?

1. **Zero Client JavaScript**: Better performance
2. **Direct Backend Access**: No API layer needed
3. **Better Security**: Secrets stay on server
4. **Improved SEO**: Faster first paint

### Why Rust (SWC/Turbopack)?

1. **Speed**: 20x faster than Babel
2. **Memory Efficiency**: Lower memory usage
3. **Native Performance**: Compiled, not interpreted
4. **Type Safety**: Rust's type system prevents bugs

### Why Monorepo?

1. **Code Sharing**: Easy to share code between packages
2. **Atomic Changes**: Update multiple packages together
3. **Consistent Versioning**: All packages stay in sync
4. **Better Testing**: Test interactions between packages

## Summary

The Next.js architecture is designed for:
- **Performance**: Fast builds, fast runtime
- **Developer Experience**: Great DX with Fast Refresh
- **Scalability**: Handle millions of users
- **Flexibility**: Support multiple rendering strategies
- **Modern Web**: Embrace latest web standards

Understanding this architecture helps you:
- Debug issues more effectively
- Make better architectural decisions
- Contribute to the framework
- Build better Next.js applications
