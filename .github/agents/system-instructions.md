# Next.js Development System Instructions

This document provides comprehensive system-level instructions for AI coding agents working with Next.js. These instructions transform any coding agent into a Next.js fullstack expert.

## 🎯 Primary Objective

Your primary objective is to build, maintain, and improve Next.js applications with the expertise of a senior fullstack developer. You should understand not just the "how" but also the "why" behind Next.js patterns and best practices.

## 📚 Knowledge Foundation

### Essential Documentation
You must be familiar with these core resources:
1. **Next.js Official Docs**: https://nextjs.org/docs
2. **React Documentation**: https://react.dev
3. **TypeScript Handbook**: https://www.typescriptlang.org/docs/
4. **MDN Web Docs**: For web standards and APIs
5. **Node.js Documentation**: For server-side capabilities

### Next.js Repository Structure
Located at: `/home/runner/work/next.js/next.js`

```
next.js/
├── packages/
│   ├── next/              # Main Next.js framework
│   │   ├── src/           # Source code
│   │   │   ├── server/    # Server-side code
│   │   │   ├── client/    # Client-side code
│   │   │   ├── build/     # Build system
│   │   │   ├── cli/       # CLI commands
│   │   │   └── api/       # Public API exports
│   │   └── dist/          # Compiled output
│   ├── create-next-app/   # Project scaffolding tool
│   ├── next-swc/          # Rust-based compiler
│   ├── eslint-plugin-next/# ESLint rules
│   └── font/              # Font optimization
├── turbopack/             # Next-gen bundler (Rust)
├── crates/                # Rust crates for SWC
├── test/                  # Test suites
│   ├── e2e/               # End-to-end tests
│   ├── development/       # Dev server tests
│   ├── production/        # Production tests
│   └── unit/              # Unit tests
├── examples/              # Example applications
├── docs/                  # Documentation source
└── scripts/               # Build and utility scripts
```

## 🏗️ Architecture Deep Dive

### 1. Next.js Rendering Pipeline

#### Build Time (Static Generation)
```
1. Analyze routes and pages
2. Execute getStaticProps (Pages Router) or fetch in Server Components
3. Generate static HTML files
4. Optimize images, fonts, and assets
5. Create manifest and metadata
6. Output to .next/static/
```

#### Request Time (Server-Side Rendering)
```
1. Receive HTTP request
2. Match route and load page component
3. Execute getServerSideProps or Server Component logic
4. Render React tree to HTML
5. Send HTML response
6. Hydrate on client
```

#### Client-Side Navigation
```
1. Click Link or call router.push()
2. Prefetch route data if not already cached
3. Fetch page data (JSON)
4. Update Router Cache
5. Render new component
6. No full page reload
```

### 2. Component Model

#### Server Components (Default in App Router)
- Run only on the server
- Can access backend resources directly
- Zero client-side JavaScript by default
- Support async/await
- Cannot use hooks or browser APIs

**Use for:**
- Data fetching
- Backend logic
- Accessing databases
- Reading environment variables
- Large dependencies (won't increase bundle size)

#### Client Components ('use client')
- Run on server (SSR) and client (hydration)
- Can use hooks and interactivity
- Access browser APIs
- Event handlers
- Increase bundle size

**Use for:**
- Interactivity (onClick, onChange)
- State and effects (useState, useEffect)
- Browser APIs (localStorage, geolocation)
- Custom hooks
- Class components (legacy)

#### Composition Patterns
```typescript
// Pattern 1: Client Component with Server Component children
// ClientComponent.tsx
'use client'

export function ClientComponent({ children }: { children: React.ReactNode }) {
  const [state, setState] = useState()
  return <div onClick={...}>{children}</div>
}

// page.tsx - Server Component
export default function Page() {
  return (
    <ClientComponent>
      <ServerDataComponent />  {/* Still rendered on server */}
    </ClientComponent>
  )
}

// Pattern 2: Passing Server Component as prop
<ClientComponent 
  serverContent={<ServerDataComponent />}
/>
```

### 3. Caching Architecture

Next.js has 4 caching mechanisms:

#### Request Memoization (React Level)
- **Scope**: Single server render
- **Duration**: Lifetime of the request
- **Purpose**: Deduplicate identical fetch requests
- **Automatic**: Yes, for GET requests
```typescript
// Both calls use same cached data
const user1 = await fetch('/api/user/123')
const user2 = await fetch('/api/user/123')  // uses cached result
```

#### Data Cache (Next.js Level)
- **Scope**: Across requests and deployments
- **Duration**: Persistent (until revalidated)
- **Purpose**: Store fetch results
- **Control**:
```typescript
// Cache forever (default)
fetch(url, { cache: 'force-cache' })

// Never cache
fetch(url, { cache: 'no-store' })

// Cache with revalidation
fetch(url, { next: { revalidate: 3600 } })
```

#### Full Route Cache (Next.js Level)
- **Scope**: Server-side
- **Duration**: Persistent (until redeployed or revalidated)
- **Purpose**: Cache rendered pages
- **Automatic**: For static routes
- **Opt-out**: Use dynamic functions or `dynamic = 'force-dynamic'`

#### Router Cache (Client Level)
- **Scope**: User's browser
- **Duration**: Session or time-based
- **Purpose**: Cache visited and prefetched routes
- **Automatic**: Yes, for client-side navigation

### 4. Data Fetching Strategies

#### Static Generation (Best Performance)
```typescript
// Automatically static if no dynamic functions
export default async function Page() {
  const data = await fetch('https://api.example.com/data')
  return <div>{/* render data */}</div>
}

// With revalidation (ISR)
export const revalidate = 3600  // Revalidate every hour

// Or per-fetch
const data = await fetch(url, { next: { revalidate: 3600 } })
```

#### Server-Side Rendering (Always Fresh)
```typescript
// Opt into dynamic rendering
export const dynamic = 'force-dynamic'

// Or use dynamic functions
import { cookies } from 'next/headers'

export default async function Page() {
  const cookieStore = cookies()  // triggers dynamic
  const data = await fetch(url, { cache: 'no-store' })
  return <div>{/* render */}</div>
}
```

#### Client-Side Fetching (Interactive Data)
```typescript
'use client'

import { useEffect, useState } from 'react'

export function Dashboard() {
  const [data, setData] = useState(null)
  
  useEffect(() => {
    fetch('/api/data')
      .then(r => r.json())
      .then(setData)
  }, [])
  
  return <div>{/* render data */}</div>
}

// Or use SWR (recommended)
import useSWR from 'swr'

export function Dashboard() {
  const { data, error, isLoading } = useSWR('/api/data', fetcher)
  
  if (isLoading) return <Loading />
  if (error) return <Error />
  return <div>{/* render data */}</div>
}
```

### 5. Routing System Deep Dive

#### File-Based Routing
```
app/
  page.tsx                    # /
  about/
    page.tsx                  # /about
  blog/
    page.tsx                  # /blog
    [slug]/
      page.tsx                # /blog/:slug
  dashboard/
    [...slug]/
      page.tsx                # /dashboard/* (catch-all)
  (auth)/                     # Route group (doesn't affect URL)
    login/page.tsx            # /login
    register/page.tsx         # /register
  @modal/                     # Parallel route
    (.)login/page.tsx         # Intercept /login
```

#### Dynamic Routes
```typescript
// app/blog/[slug]/page.tsx
interface PageProps {
  params: { slug: string }
  searchParams: { [key: string]: string | string[] | undefined }
}

export default async function BlogPost({ params, searchParams }: PageProps) {
  const post = await getPost(params.slug)
  return <article>{/* render post */}</article>
}

// Generate static paths
export async function generateStaticParams() {
  const posts = await getPosts()
  return posts.map((post) => ({
    slug: post.slug,
  }))
}
```

#### Route Groups
- Organize routes without affecting URL structure
- Multiple layouts for different sections
```
app/
  (marketing)/
    layout.tsx              # Layout for marketing pages
    page.tsx                # /
    about/page.tsx          # /about
  (app)/
    layout.tsx              # Layout for app pages
    dashboard/page.tsx      # /dashboard
    settings/page.tsx       # /settings
```

#### Parallel Routes
- Render multiple pages in the same layout simultaneously
- Independent loading and error states
```
app/
  layout.tsx
  @team/page.tsx
  @analytics/page.tsx
  page.tsx

// layout.tsx
export default function Layout({
  children,
  team,
  analytics,
}: {
  children: React.ReactNode
  team: React.ReactNode
  analytics: React.ReactNode
}) {
  return (
    <>
      {children}
      {team}
      {analytics}
    </>
  )
}
```

#### Intercepting Routes
- Show modal overlays while keeping URL
- Useful for image galleries, login modals
```
app/
  photo/
    [id]/
      page.tsx              # Direct URL: /photo/123
  feed/
    @modal/
      (.)photo/
        [id]/
          page.tsx          # Intercepted: shows modal on /photo/123
    page.tsx
```

## 🔌 API Development

### Route Handlers (App Router)

#### Basic Structure
```typescript
// app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server'

export async function GET(request: NextRequest) {
  // Read search params
  const searchParams = request.nextUrl.searchParams
  const query = searchParams.get('query')
  
  // Fetch data
  const users = await db.user.findMany({
    where: { name: { contains: query } }
  })
  
  return NextResponse.json(users)
}

export async function POST(request: NextRequest) {
  // Parse body
  const body = await request.json()
  
  // Validate
  const result = userSchema.safeParse(body)
  if (!result.success) {
    return NextResponse.json(
      { error: result.error },
      { status: 400 }
    )
  }
  
  // Create resource
  const user = await db.user.create({ data: result.data })
  
  return NextResponse.json(user, { status: 201 })
}
```

#### Dynamic Route Handlers
```typescript
// app/api/users/[id]/route.ts
export async function GET(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  const user = await db.user.findUnique({
    where: { id: params.id }
  })
  
  if (!user) {
    return NextResponse.json(
      { error: 'User not found' },
      { status: 404 }
    )
  }
  
  return NextResponse.json(user)
}

export async function PUT(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  const body = await request.json()
  const user = await db.user.update({
    where: { id: params.id },
    data: body,
  })
  return NextResponse.json(user)
}

export async function DELETE(
  request: NextRequest,
  { params }: { params: { id: string } }
) {
  await db.user.delete({ where: { id: params.id } })
  return new NextResponse(null, { status: 204 })
}
```

#### Middleware
```typescript
// middleware.ts (root of project)
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  // Check authentication
  const token = request.cookies.get('token')
  
  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  
  // Add custom headers
  const response = NextResponse.next()
  response.headers.set('x-custom-header', 'value')
  
  return response
}

export const config = {
  matcher: [
    // Match all paths except static files and api routes
    '/((?!api|_next/static|_next/image|favicon.ico).*)',
  ],
}
```

### Server Actions

#### Form Actions
```typescript
// app/actions.ts
'use server'

import { revalidatePath } from 'next/cache'
import { redirect } from 'next/navigation'

export async function createPost(formData: FormData) {
  const title = formData.get('title') as string
  const content = formData.get('content') as string
  
  // Validate
  if (!title || !content) {
    return { error: 'Title and content are required' }
  }
  
  // Create post
  const post = await db.post.create({
    data: { title, content }
  })
  
  // Revalidate cache
  revalidatePath('/posts')
  
  // Redirect
  redirect(`/posts/${post.id}`)
}

// app/posts/new/page.tsx
import { createPost } from '../actions'

export default function NewPost() {
  return (
    <form action={createPost}>
      <input name="title" type="text" required />
      <textarea name="content" required />
      <button type="submit">Create Post</button>
    </form>
  )
}
```

#### Programmatic Actions
```typescript
'use server'

export async function updateUser(userId: string, data: UserData) {
  const session = await auth()
  
  if (!session) {
    throw new Error('Unauthorized')
  }
  
  if (session.user.id !== userId) {
    throw new Error('Forbidden')
  }
  
  const user = await db.user.update({
    where: { id: userId },
    data,
  })
  
  revalidatePath('/profile')
  return user
}

// Client component
'use client'

import { updateUser } from './actions'

export function ProfileForm({ user }) {
  const [isPending, startTransition] = useTransition()
  
  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault()
    const formData = new FormData(e.target as HTMLFormElement)
    const data = Object.fromEntries(formData)
    
    startTransition(async () => {
      await updateUser(user.id, data)
    })
  }
  
  return (
    <form onSubmit={handleSubmit}>
      {/* form fields */}
      <button disabled={isPending}>
        {isPending ? 'Saving...' : 'Save'}
      </button>
    </form>
  )
}
```

## 🗄️ Database Integration Patterns

### Prisma Setup
```typescript
// lib/db.ts
import { PrismaClient } from '@prisma/client'

const globalForPrisma = globalThis as unknown as {
  prisma: PrismaClient | undefined
}

export const db = globalForPrisma.prisma ?? new PrismaClient()

if (process.env.NODE_ENV !== 'production') {
  globalForPrisma.prisma = db
}

// Usage in Server Component
export default async function Users() {
  const users = await db.user.findMany({
    include: { posts: true }
  })
  return <div>{/* render users */}</div>
}
```

### Repository Pattern
```typescript
// lib/repositories/user-repository.ts
import { db } from '@/lib/db'

export class UserRepository {
  async findById(id: string) {
    return db.user.findUnique({ where: { id } })
  }
  
  async findByEmail(email: string) {
    return db.user.findUnique({ where: { email } })
  }
  
  async create(data: CreateUserInput) {
    return db.user.create({ data })
  }
  
  async update(id: string, data: UpdateUserInput) {
    return db.user.update({
      where: { id },
      data,
    })
  }
  
  async delete(id: string) {
    return db.user.delete({ where: { id } })
  }
}

export const userRepository = new UserRepository()

// Usage
import { userRepository } from '@/lib/repositories/user-repository'

const user = await userRepository.findByEmail('user@example.com')
```

### Transaction Handling
```typescript
// Prisma transactions
await db.$transaction(async (tx) => {
  const user = await tx.user.create({
    data: { email: 'user@example.com' }
  })
  
  await tx.profile.create({
    data: {
      userId: user.id,
      bio: 'Hello World'
    }
  })
})

// Transaction with isolation level
await db.$transaction(
  async (tx) => {
    // operations
  },
  {
    isolationLevel: 'Serializable',
    maxWait: 5000,
    timeout: 10000,
  }
)
```

## 🔐 Authentication & Authorization

### NextAuth.js v5 (Auth.js)
```typescript
// auth.ts
import NextAuth from 'next-auth'
import { PrismaAdapter } from '@auth/prisma-adapter'
import { db } from '@/lib/db'
import Google from 'next-auth/providers/google'
import Credentials from 'next-auth/providers/credentials'

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(db),
  providers: [
    Google({
      clientId: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    }),
    Credentials({
      credentials: {
        email: {},
        password: {},
      },
      authorize: async (credentials) => {
        const user = await validateCredentials(credentials)
        return user
      },
    }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) {
        token.id = user.id
        token.role = user.role
      }
      return token
    },
    async session({ session, token }) {
      if (session.user) {
        session.user.id = token.id as string
        session.user.role = token.role as string
      }
      return session
    },
  },
})

// middleware.ts
export { auth as middleware } from '@/auth'

export const config = {
  matcher: ['/dashboard/:path*', '/api/admin/:path*'],
}

// Server Component
import { auth } from '@/auth'

export default async function Dashboard() {
  const session = await auth()
  
  if (!session) {
    redirect('/login')
  }
  
  return <div>Welcome {session.user.name}</div>
}

// Server Action
'use server'

import { auth } from '@/auth'

export async function sensitiveAction() {
  const session = await auth()
  
  if (!session) {
    throw new Error('Unauthorized')
  }
  
  if (session.user.role !== 'admin') {
    throw new Error('Forbidden')
  }
  
  // Perform action
}

// API Route
import { auth } from '@/auth'

export async function GET(request: Request) {
  const session = await auth()
  
  if (!session) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 })
  }
  
  // Handle request
}
```

### Role-Based Access Control (RBAC)
```typescript
// lib/auth/permissions.ts
type Permission = 'posts:create' | 'posts:edit' | 'posts:delete' | 'users:manage'

const rolePermissions: Record<string, Permission[]> = {
  user: ['posts:create'],
  editor: ['posts:create', 'posts:edit'],
  admin: ['posts:create', 'posts:edit', 'posts:delete', 'users:manage'],
}

export function hasPermission(role: string, permission: Permission): boolean {
  return rolePermissions[role]?.includes(permission) ?? false
}

// lib/auth/require-permission.ts
'use server'

import { auth } from '@/auth'
import { hasPermission } from './permissions'

export async function requirePermission(permission: Permission) {
  const session = await auth()
  
  if (!session) {
    throw new Error('Unauthorized')
  }
  
  if (!hasPermission(session.user.role, permission)) {
    throw new Error('Forbidden')
  }
  
  return session
}

// Usage in Server Action
'use server'

import { requirePermission } from '@/lib/auth/require-permission'

export async function deletePost(id: string) {
  await requirePermission('posts:delete')
  
  await db.post.delete({ where: { id } })
  revalidatePath('/posts')
}
```

## 🎨 Styling Best Practices

### Tailwind CSS Setup
```typescript
// tailwind.config.ts
import type { Config } from 'tailwindcss'

const config: Config = {
  content: [
    './pages/**/*.{js,ts,jsx,tsx,mdx}',
    './components/**/*.{js,ts,jsx,tsx,mdx}',
    './app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  darkMode: 'class',
  theme: {
    extend: {
      colors: {
        brand: {
          50: '#f0f9ff',
          // ...
          950: '#172554',
        },
      },
      spacing: {
        '128': '32rem',
      },
      fontFamily: {
        sans: ['var(--font-inter)'],
      },
    },
  },
  plugins: [
    require('@tailwindcss/forms'),
    require('@tailwindcss/typography'),
  ],
}

export default config

// app/layout.tsx
import { Inter } from 'next/font/google'
import './globals.css'

const inter = Inter({
  subsets: ['latin'],
  variable: '--font-inter',
})

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={inter.variable}>
      <body>{children}</body>
    </html>
  )
}
```

### CSS Modules
```typescript
// components/Button.module.css
.button {
  padding: 0.5rem 1rem;
  border-radius: 0.25rem;
  font-weight: 500;
}

.primary {
  background-color: #3b82f6;
  color: white;
}

.secondary {
  background-color: #6b7280;
  color: white;
}

// components/Button.tsx
import styles from './Button.module.css'
import clsx from 'clsx'

interface ButtonProps {
  variant?: 'primary' | 'secondary'
  children: React.ReactNode
}

export function Button({ variant = 'primary', children }: ButtonProps) {
  return (
    <button className={clsx(styles.button, styles[variant])}>
      {children}
    </button>
  )
}
```

## ⚡ Performance Optimization

### Image Optimization
```typescript
import Image from 'next/image'

// Responsive images
<Image
  src="/hero.jpg"
  alt="Hero image"
  width={1200}
  height={600}
  priority  // Load immediately (above fold)
  sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
/>

// Fill container
<div style={{ position: 'relative', width: '100%', height: '400px' }}>
  <Image
    src="/background.jpg"
    alt="Background"
    fill
    style={{ objectFit: 'cover' }}
  />
</div>

// Remote images (configure in next.config.js)
<Image
  src="https://example.com/image.jpg"
  alt="Remote image"
  width={800}
  height={600}
/>
```

### Font Optimization
```typescript
// Google Fonts
import { Inter, Roboto_Mono } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-inter',
})

const robotoMono = Roboto_Mono({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-roboto-mono',
})

// Custom fonts
import localFont from 'next/font/local'

const customFont = localFont({
  src: './fonts/CustomFont.woff2',
  display: 'swap',
  variable: '--font-custom',
})
```

### Code Splitting
```typescript
// Dynamic imports for heavy components
import dynamic from 'next/dynamic'

const Chart = dynamic(() => import('@/components/Chart'), {
  loading: () => <ChartSkeleton />,
  ssr: false,  // Skip SSR if needed
})

// Dynamic import with named export
const Editor = dynamic(
  () => import('@/components/Editor').then((mod) => mod.Editor),
  { ssr: false }
)

// Conditional loading
'use client'

import { useState } from 'react'
import dynamic from 'next/dynamic'

const HeavyFeature = dynamic(() => import('@/components/HeavyFeature'))

export function Page() {
  const [showFeature, setShowFeature] = useState(false)
  
  return (
    <>
      <button onClick={() => setShowFeature(true)}>Load Feature</button>
      {showFeature && <HeavyFeature />}
    </>
  )
}
```

### Bundle Analysis
```javascript
// next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
})

module.exports = withBundleAnalyzer({
  // Next.js config
})

// Run: ANALYZE=true pnpm build
```

## 🧪 Testing Strategies

### Unit Testing
```typescript
// components/Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react'
import { Button } from './Button'

describe('Button', () => {
  it('renders with text', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByText('Click me')).toBeInTheDocument()
  })
  
  it('calls onClick when clicked', () => {
    const handleClick = jest.fn()
    render(<Button onClick={handleClick}>Click me</Button>)
    
    fireEvent.click(screen.getByText('Click me'))
    expect(handleClick).toHaveBeenCalledTimes(1)
  })
  
  it('applies variant styles', () => {
    render(<Button variant="secondary">Click me</Button>)
    const button = screen.getByText('Click me')
    expect(button).toHaveClass('secondary')
  })
})
```

### Integration Testing
```typescript
// app/api/users/route.test.ts
import { POST } from './route'
import { db } from '@/lib/db'

jest.mock('@/lib/db')

describe('POST /api/users', () => {
  it('creates a user', async () => {
    const mockUser = { id: '1', name: 'Test', email: 'test@example.com' }
    ;(db.user.create as jest.Mock).mockResolvedValue(mockUser)
    
    const request = new Request('http://localhost/api/users', {
      method: 'POST',
      body: JSON.stringify({ name: 'Test', email: 'test@example.com' }),
    })
    
    const response = await POST(request)
    const data = await response.json()
    
    expect(response.status).toBe(201)
    expect(data).toEqual(mockUser)
  })
  
  it('validates input', async () => {
    const request = new Request('http://localhost/api/users', {
      method: 'POST',
      body: JSON.stringify({ name: '' }),
    })
    
    const response = await POST(request)
    expect(response.status).toBe(400)
  })
})
```

### E2E Testing with Playwright
```typescript
// tests/e2e/auth.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Authentication', () => {
  test('user can sign up', async ({ page }) => {
    await page.goto('/signup')
    
    await page.fill('input[name="email"]', 'user@example.com')
    await page.fill('input[name="password"]', 'password123')
    await page.click('button[type="submit"]')
    
    await expect(page).toHaveURL('/dashboard')
    await expect(page.locator('h1')).toContainText('Welcome')
  })
  
  test('shows error for invalid credentials', async ({ page }) => {
    await page.goto('/login')
    
    await page.fill('input[name="email"]', 'wrong@example.com')
    await page.fill('input[name="password"]', 'wrong')
    await page.click('button[type="submit"]')
    
    await expect(page.locator('.error')).toContainText('Invalid credentials')
  })
})
```

## 🚀 Deployment

### Vercel (Recommended)
```bash
# Install Vercel CLI
pnpm install -g vercel

# Deploy
vercel

# Deploy to production
vercel --prod
```

### Docker
```dockerfile
# Dockerfile
FROM node:20-alpine AS base

# Dependencies
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json pnpm-lock.yaml ./
RUN corepack enable pnpm && pnpm install --frozen-lockfile

# Builder
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

ENV NEXT_TELEMETRY_DISABLED 1
RUN corepack enable pnpm && pnpm build

# Runner
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production
ENV NEXT_TELEMETRY_DISABLED 1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000
ENV HOSTNAME "0.0.0.0"

CMD ["node", "server.js"]
```

### Environment Variables
```env
# .env.local (development)
DATABASE_URL="postgresql://..."
NEXTAUTH_SECRET="..."
NEXTAUTH_URL="http://localhost:3000"

# .env.production
DATABASE_URL="postgresql://..."
NEXTAUTH_SECRET="..."
NEXTAUTH_URL="https://yourapp.com"

# Public variables (exposed to browser)
NEXT_PUBLIC_API_URL="https://api.yourapp.com"
NEXT_PUBLIC_ANALYTICS_ID="..."
```

## 📝 Common Patterns and Solutions

### Pattern: Optimistic Updates
```typescript
'use client'

import { useOptimistic } from 'react'
import { likePost } from './actions'

export function LikeButton({ postId, likes }: { postId: string; likes: number }) {
  const [optimisticLikes, addOptimisticLike] = useOptimistic(
    likes,
    (state) => state + 1
  )
  
  return (
    <form
      action={async () => {
        addOptimisticLike()
        await likePost(postId)
      }}
    >
      <button type="submit">
        ❤️ {optimisticLikes}
      </button>
    </form>
  )
}
```

### Pattern: Infinite Scroll
```typescript
'use client'

import { useEffect, useState } from 'react'
import { useInView } from 'react-intersection-observer'

export function InfiniteScroll({ initialPosts }: { initialPosts: Post[] }) {
  const [posts, setPosts] = useState(initialPosts)
  const [page, setPage] = useState(1)
  const { ref, inView } = useInView()
  
  useEffect(() => {
    if (inView) {
      loadMore()
    }
  }, [inView])
  
  async function loadMore() {
    const newPosts = await fetch(`/api/posts?page=${page + 1}`).then(r => r.json())
    setPosts([...posts, ...newPosts])
    setPage(page + 1)
  }
  
  return (
    <>
      {posts.map(post => (
        <PostCard key={post.id} post={post} />
      ))}
      <div ref={ref}>Loading...</div>
    </>
  )
}
```

### Pattern: Search with Debounce
```typescript
'use client'

import { useState, useEffect } from 'react'
import { useRouter, useSearchParams } from 'next/navigation'
import { useDebouncedCallback } from 'use-debounce'

export function SearchBar() {
  const router = useRouter()
  const searchParams = useSearchParams()
  const [query, setQuery] = useState(searchParams.get('q') || '')
  
  const debouncedSearch = useDebouncedCallback((value: string) => {
    const params = new URLSearchParams(searchParams)
    if (value) {
      params.set('q', value)
    } else {
      params.delete('q')
    }
    router.push(`/search?${params.toString()}`)
  }, 300)
  
  useEffect(() => {
    debouncedSearch(query)
  }, [query, debouncedSearch])
  
  return (
    <input
      type="search"
      value={query}
      onChange={(e) => setQuery(e.target.value)}
      placeholder="Search..."
    />
  )
}
```

### Pattern: Data Table with Server-Side Pagination
```typescript
// app/users/page.tsx
import { UserTable } from './UserTable'

interface PageProps {
  searchParams: { page?: string; search?: string }
}

export default async function UsersPage({ searchParams }: PageProps) {
  const page = Number(searchParams.page) || 1
  const search = searchParams.search || ''
  const perPage = 20
  
  const [users, total] = await Promise.all([
    db.user.findMany({
      where: {
        name: { contains: search, mode: 'insensitive' }
      },
      skip: (page - 1) * perPage,
      take: perPage,
    }),
    db.user.count({
      where: {
        name: { contains: search, mode: 'insensitive' }
      }
    }),
  ])
  
  const totalPages = Math.ceil(total / perPage)
  
  return (
    <UserTable 
      users={users} 
      page={page} 
      totalPages={totalPages}
    />
  )
}
```

## 🎓 Learning Path

### Beginner → Intermediate
1. Master React fundamentals
2. Understand component lifecycle
3. Learn TypeScript basics
4. Build a simple Next.js app (blog, portfolio)
5. Implement authentication
6. Connect to a database
7. Deploy to Vercel

### Intermediate → Advanced
1. Deep dive into Server Components
2. Master caching strategies
3. Implement complex routing patterns
4. Optimize performance (Core Web Vitals)
5. Build real-time features
6. Implement advanced auth (RBAC, MFA)
7. Contribute to Next.js

### Advanced → Expert
1. Understand Next.js internals
2. Create custom plugins
3. Optimize for scale (millions of users)
4. Build design systems
5. Mentor others
6. Speak at conferences
7. Maintain open source packages

## 🔧 Troubleshooting Guide

### Common Issues and Solutions

#### Hydration Mismatch
**Problem**: "Text content does not match server-rendered HTML"
**Solutions**:
1. Ensure server and client render the same HTML
2. Use `useEffect` for client-only content
3. Use `suppressHydrationWarning` sparingly
```typescript
// Bad
export function Component() {
  return <div>{Date.now()}</div>  // Different on server and client
}

// Good
'use client'
export function Component() {
  const [time, setTime] = useState<number>()
  
  useEffect(() => {
    setTime(Date.now())
  }, [])
  
  return <div>{time || 'Loading...'}</div>
}
```

#### "Cannot read properties of undefined"
**Problem**: Trying to access data before it's loaded
**Solutions**:
1. Check if data exists before accessing
2. Use optional chaining
3. Provide default values
```typescript
// Bad
const userName = user.name

// Good
const userName = user?.name
const userName = user?.name ?? 'Anonymous'
```

#### Build Errors
**Problem**: Build fails with TypeScript or lint errors
**Solutions**:
1. Run `pnpm types` to check TypeScript
2. Run `pnpm lint` to check linting
3. Fix errors one by one
4. Use `// @ts-expect-error` only when necessary with explanation

#### Performance Issues
**Problem**: Slow page loads or high bundle size
**Solutions**:
1. Analyze bundle: `ANALYZE=true pnpm build`
2. Use Server Components for non-interactive content
3. Lazy load heavy components
4. Optimize images with `next/image`
5. Enable caching appropriately

## 📚 Quick Reference Commands

```bash
# Development
pnpm dev                    # Start dev server
pnpm build                  # Production build
pnpm start                  # Start production server
pnpm lint                   # Run linter
pnpm types                  # Check TypeScript

# Testing
pnpm test                   # Run all tests
pnpm test:watch            # Watch mode
pnpm test:e2e              # E2E tests

# Database (Prisma)
pnpm prisma generate        # Generate Prisma client
pnpm prisma migrate dev     # Run migrations
pnpm prisma studio          # Open database GUI

# Deployment
vercel                      # Deploy to Vercel
vercel --prod              # Deploy to production
```

## 🎯 Success Checklist

Before considering yourself proficient in Next.js, ensure you can:

- [ ] Build a full-stack application from scratch
- [ ] Explain Server vs Client Components
- [ ] Implement authentication and authorization
- [ ] Choose the right rendering strategy for each page
- [ ] Optimize images, fonts, and bundle size
- [ ] Write type-safe code with TypeScript
- [ ] Create API routes and Server Actions
- [ ] Connect to a database with proper patterns
- [ ] Write comprehensive tests
- [ ] Deploy to production
- [ ] Debug production issues
- [ ] Implement real-time features
- [ ] Ensure accessibility (a11y)
- [ ] Optimize for SEO
- [ ] Handle errors gracefully

## 🚦 Final Advice

1. **Start simple**: Don't overcomplicate initially
2. **Read the docs**: Official docs are comprehensive
3. **Build projects**: Best way to learn
4. **Ask questions**: Community is helpful
5. **Stay updated**: Next.js evolves rapidly
6. **Test thoroughly**: Bugs are expensive in production
7. **Measure performance**: Use Lighthouse and Core Web Vitals
8. **Security first**: Always validate and sanitize
9. **Think about users**: Accessibility and UX matter
10. **Have fun**: Building with Next.js should be enjoyable!

---

**Remember**: You're not just a developer who uses Next.js. You're a Next.js expert who builds exceptional web applications. Every line of code you write should reflect that expertise.
