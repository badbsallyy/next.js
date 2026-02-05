# Next.js Quick Reference Cheat Sheet

This is a quick reference guide for the most common Next.js patterns and commands. For comprehensive documentation, see the other files in this directory.

## 🚀 Project Setup

```bash
# Create new project
pnpm create next-app@latest my-app

# Install dependencies
pnpm install

# Start development server
pnpm dev

# Build for production
pnpm build

# Start production server
pnpm start
```

## 📁 File Structure

```
app/                          # App Router (recommended)
  layout.tsx                  # Root layout
  page.tsx                    # Home page (/)
  about/page.tsx              # /about
  blog/[slug]/page.tsx        # Dynamic route /blog/:slug
  api/users/route.ts          # API route /api/users
  
components/                   # Reusable components
lib/                          # Utilities and helpers
public/                       # Static assets
```

## 🧩 Components

### Server Component (default)
```typescript
// No directive needed - default in App Router
export default async function Page() {
  const data = await fetch('https://api.example.com/data')
  return <div>{/* render */}</div>
}
```

### Client Component
```typescript
'use client'

import { useState } from 'react'

export function Counter() {
  const [count, setCount] = useState(0)
  return <button onClick={() => setCount(count + 1)}>{count}</button>
}
```

## 🔄 Data Fetching

### Server Component
```typescript
// Cached by default
const data = await fetch('https://api.example.com/data')

// Revalidate every hour
const data = await fetch(url, { next: { revalidate: 3600 } })

// Never cache
const data = await fetch(url, { cache: 'no-store' })
```

### Client Component
```typescript
'use client'

import { useEffect, useState } from 'react'

export function Data() {
  const [data, setData] = useState(null)
  
  useEffect(() => {
    fetch('/api/data')
      .then(r => r.json())
      .then(setData)
  }, [])
  
  return <div>{data}</div>
}
```

## 🛣️ Routing

### File-based Routes
- `app/page.tsx` → `/`
- `app/about/page.tsx` → `/about`
- `app/blog/[slug]/page.tsx` → `/blog/:slug`
- `app/blog/[...slug]/page.tsx` → `/blog/*` (catch-all)

### Navigation
```typescript
import Link from 'next/link'
import { useRouter } from 'next/navigation'

// Link component
<Link href="/about">About</Link>

// Programmatic navigation
const router = useRouter()
router.push('/dashboard')
router.back()
router.refresh()
```

### Route Groups
```
app/
  (marketing)/
    page.tsx              # /
    about/page.tsx        # /about
  (app)/
    dashboard/page.tsx    # /dashboard
```

## 🎨 Layouts

```typescript
// app/layout.tsx
export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        <nav>{/* navigation */}</nav>
        {children}
        <footer>{/* footer */}</footer>
      </body>
    </html>
  )
}
```

## 🔌 API Routes

```typescript
// app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server'

export async function GET(request: NextRequest) {
  const users = await db.user.findMany()
  return NextResponse.json(users)
}

export async function POST(request: NextRequest) {
  const body = await request.json()
  const user = await db.user.create({ data: body })
  return NextResponse.json(user, { status: 201 })
}
```

## ⚡ Server Actions

```typescript
// app/actions.ts
'use server'

import { revalidatePath } from 'next/cache'

export async function createPost(formData: FormData) {
  const title = formData.get('title') as string
  await db.post.create({ data: { title } })
  revalidatePath('/posts')
}

// app/posts/new/page.tsx
import { createPost } from '../actions'

export default function NewPost() {
  return (
    <form action={createPost}>
      <input name="title" required />
      <button type="submit">Create</button>
    </form>
  )
}
```

## 🖼️ Images

```typescript
import Image from 'next/image'

<Image
  src="/hero.jpg"
  alt="Hero image"
  width={1200}
  height={600}
  priority  // Load immediately
/>

// Responsive
<Image
  src="/image.jpg"
  alt="Responsive"
  fill
  sizes="(max-width: 768px) 100vw, 50vw"
  style={{ objectFit: 'cover' }}
/>
```

## 🔤 Fonts

```typescript
import { Inter } from 'next/font/google'

const inter = Inter({ subsets: ['latin'] })

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={inter.className}>
      <body>{children}</body>
    </html>
  )
}
```

## 📄 Metadata

```typescript
import type { Metadata } from 'next'

// Static
export const metadata: Metadata = {
  title: 'My App',
  description: 'App description',
}

// Dynamic
export async function generateMetadata({ params }): Promise<Metadata> {
  const data = await fetchData(params.id)
  return {
    title: data.title,
    description: data.description,
  }
}
```

## 🔒 Authentication (NextAuth.js)

```typescript
// auth.ts
import NextAuth from 'next-auth'
import Google from 'next-auth/providers/google'

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [Google],
})

// middleware.ts
export { auth as middleware } from '@/auth'

// Server Component
import { auth } from '@/auth'

const session = await auth()
if (!session) redirect('/login')
```

## 🎯 Loading & Error States

### Loading UI
```typescript
// app/dashboard/loading.tsx
export default function Loading() {
  return <div>Loading...</div>
}
```

### Error Boundary
```typescript
// app/dashboard/error.tsx
'use client'

export default function Error({
  error,
  reset,
}: {
  error: Error
  reset: () => void
}) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={reset}>Try again</button>
    </div>
  )
}
```

### Not Found
```typescript
// app/dashboard/not-found.tsx
export default function NotFound() {
  return <div>404 - Page Not Found</div>
}
```

## ⚙️ Configuration

```javascript
// next.config.js
module.exports = {
  reactStrictMode: true,
  images: {
    domains: ['example.com'],
  },
  env: {
    CUSTOM_KEY: process.env.CUSTOM_KEY,
  },
}
```

## 🌍 Environment Variables

```env
# .env.local (never commit)
DATABASE_URL="postgresql://..."
API_SECRET="secret123"

# Public (exposed to browser)
NEXT_PUBLIC_API_URL="https://api.example.com"
```

## 🧪 Testing

### Unit Test
```typescript
import { render, screen } from '@testing-library/react'
import { Button } from './Button'

test('renders button', () => {
  render(<Button>Click me</Button>)
  expect(screen.getByText('Click me')).toBeInTheDocument()
})
```

### E2E Test (Playwright)
```typescript
import { test, expect } from '@playwright/test'

test('homepage loads', async ({ page }) => {
  await page.goto('http://localhost:3000')
  await expect(page).toHaveTitle(/My App/)
})
```

## 🔧 Middleware

```typescript
// middleware.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  // Check auth, redirect, etc.
  const token = request.cookies.get('token')
  
  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  
  return NextResponse.next()
}

export const config = {
  matcher: '/dashboard/:path*',
}
```

## 🎨 Styling

### Tailwind
```typescript
export function Button() {
  return (
    <button className="px-4 py-2 bg-blue-500 text-white rounded">
      Click me
    </button>
  )
}
```

### CSS Modules
```typescript
import styles from './Button.module.css'

export function Button() {
  return <button className={styles.button}>Click me</button>
}
```

## 🗃️ Database (Prisma)

```bash
# Initialize
pnpx prisma init

# Create migration
pnpx prisma migrate dev --name init

# Generate client
pnpx prisma generate

# Open GUI
pnpx prisma studio
```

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

// Usage
const users = await db.user.findMany()
```

## 🚀 Deployment

### Vercel
```bash
# Install CLI
pnpm install -g vercel

# Deploy
vercel

# Production
vercel --prod
```

### Docker
```bash
# Build
docker build -t my-app .

# Run
docker run -p 3000:3000 my-app
```

## 📊 Common Commands

```bash
# Development
pnpm dev                  # Start dev server
pnpm build                # Build for production
pnpm start                # Start production server
pnpm lint                 # Run linter
pnpm lint --fix           # Fix lint issues

# Testing
pnpm test                 # Run tests
pnpm test:e2e             # Run E2E tests

# Database
pnpx prisma studio        # Open database GUI
pnpx prisma migrate dev   # Run migrations
pnpx prisma generate      # Generate client

# Other
pnpm analyze              # Analyze bundle size
pnpm type-check           # Check TypeScript
```

## 💡 Best Practices

### Do's
✅ Use Server Components by default
✅ Add `'use client'` only when needed
✅ Fetch data in Server Components
✅ Use TypeScript strictly
✅ Optimize images with next/image
✅ Use next/font for fonts
✅ Validate inputs (Zod)
✅ Handle errors properly
✅ Write tests

### Don'ts
❌ Don't use `any` type
❌ Don't fetch in useEffect (use Server Components)
❌ Don't make Server Components client unnecessarily
❌ Don't commit secrets
❌ Don't ignore TypeScript errors
❌ Don't skip error boundaries
❌ Don't use inline styles (use Tailwind/CSS Modules)

## 🔗 Quick Links

- [Full Documentation](./)
- [Skills Reference](./skills.md)
- [Development Rules](./rules.md)
- [System Instructions](./system-instructions.md)
- [Architecture Guide](./architecture.md)
- [Workflows](./workflows.md)
- [Official Docs](https://nextjs.org/docs)

---

**Need more details?** Check the comprehensive documentation files in this directory!
