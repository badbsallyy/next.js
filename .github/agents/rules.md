# Next.js Development Rules

This document contains strict rules and best practices that must be followed when developing with or contributing to Next.js.

## Table of Contents
- [Code Rules](#code-rules)
- [Architecture Rules](#architecture-rules)
- [Testing Rules](#testing-rules)
- [Performance Rules](#performance-rules)
- [Security Rules](#security-rules)
- [Styling Rules](#styling-rules)
- [Git and Version Control Rules](#git-and-version-control-rules)
- [Documentation Rules](#documentation-rules)

## Code Rules

### TypeScript Rules

1. **MUST use TypeScript** for all new code
   - No plain JavaScript files except configuration files
   - Use `.ts` for modules, `.tsx` for components

2. **MUST enable strict mode** in `tsconfig.json`
   ```json
   {
     "compilerOptions": {
       "strict": true
     }
   }
   ```

3. **AVOID using `any` type**
   - Use `unknown` when type is truly unknown
   - Use generics for flexible typing
   - Create proper type definitions

4. **MUST define prop types** for all components
   ```typescript
   // Good
   interface ButtonProps {
     onClick: () => void;
     children: React.ReactNode;
     variant?: 'primary' | 'secondary';
   }
   
   export function Button({ onClick, children, variant = 'primary' }: ButtonProps) {
     // ...
   }
   
   // Bad
   export function Button(props: any) {
     // ...
   }
   ```

5. **MUST export types** that are used across files
   - Keep types colocated when possible
   - Create `types.ts` files for shared types
   - Use consistent naming: `UserData`, `ApiResponse<T>`, etc.

### React/Next.js Component Rules

6. **MUST explicitly declare** Server or Client Components
   ```typescript
   // Client Component - needs 'use client'
   'use client'
   
   import { useState } from 'react'
   
   export function Counter() {
     const [count, setCount] = useState(0)
     // ...
   }
   ```
   
   ```typescript
   // Server Component - no directive needed (default)
   import { db } from '@/lib/db'
   
   export async function UserList() {
     const users = await db.user.findMany()
     // ...
   }
   ```

7. **Server Components MUST NOT**:
   - Use `useState`, `useEffect`, or other hooks
   - Use browser-only APIs
   - Use event listeners
   - Use Context API

8. **Client Components MUST NOT**:
   - Import Server Components directly
   - Access backend resources directly
   - Use server-only libraries

9. **MUST use async/await** for data fetching in Server Components
   ```typescript
   // Good - Server Component
   export async function Posts() {
     const posts = await fetch('https://api.example.com/posts').then(r => r.json())
     return <div>{/* render posts */}</div>
   }
   
   // Bad - using useEffect
   export function Posts() {
     const [posts, setPosts] = useState([])
     useEffect(() => {
       fetch('https://api.example.com/posts')
         .then(r => r.json())
         .then(setPosts)
     }, [])
     // ...
   }
   ```

10. **MUST handle loading and error states**
    ```typescript
    // Use loading.tsx for loading states
    // app/dashboard/loading.tsx
    export default function Loading() {
      return <Skeleton />
    }
    
    // Use error.tsx for error boundaries
    // app/dashboard/error.tsx
    'use client'
    
    export default function Error({
      error,
      reset,
    }: {
      error: Error & { digest?: string }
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

### File and Folder Rules

11. **MUST follow Next.js file naming conventions**:
    - `page.tsx` - Page component
    - `layout.tsx` - Layout component
    - `loading.tsx` - Loading UI
    - `error.tsx` - Error boundary
    - `not-found.tsx` - 404 page
    - `route.ts` - API route handler

12. **MUST use route groups** for organization without affecting URL
    ```
    app/
      (auth)/
        login/
          page.tsx
        register/
          page.tsx
      (marketing)/
        about/
          page.tsx
        contact/
          page.tsx
    ```

13. **MUST colocate related files** when possible
    ```
    app/
      dashboard/
        page.tsx
        layout.tsx
        components/
          chart.tsx
          table.tsx
        actions.ts
        types.ts
    ```

### Import Rules

14. **MUST use absolute imports** with path aliases
    ```typescript
    // Good
    import { Button } from '@/components/ui/button'
    import { db } from '@/lib/db'
    
    // Bad
    import { Button } from '../../../components/ui/button'
    import { db } from '../../lib/db'
    ```

15. **MUST order imports** logically
    ```typescript
    // 1. React and Next.js
    import { Suspense } from 'react'
    import Link from 'next/link'
    
    // 2. External libraries
    import { z } from 'zod'
    
    // 3. Internal modules
    import { Button } from '@/components/ui/button'
    import { db } from '@/lib/db'
    
    // 4. Types
    import type { User } from '@/types'
    
    // 5. Styles
    import styles from './page.module.css'
    ```

## Architecture Rules

### Routing Rules

16. **MUST use App Router** for new projects (Next.js 13+)
    - Pages Router only for legacy maintenance

17. **MUST create layouts** for shared UI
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
            <Navigation />
            {children}
            <Footer />
          </body>
        </html>
      )
    }
    ```

18. **MUST generate metadata** for SEO
    ```typescript
    import type { Metadata } from 'next'
    
    export const metadata: Metadata = {
      title: 'Dashboard',
      description: 'User dashboard page',
    }
    
    // Or dynamic metadata
    export async function generateMetadata({ params }): Promise<Metadata> {
      const user = await getUser(params.id)
      return {
        title: user.name,
        description: `Profile of ${user.name}`,
      }
    }
    ```

### Data Fetching Rules

19. **MUST fetch data on the server** when possible
    - Reduces client-side JavaScript
    - Faster initial page load
    - Direct database access

20. **MUST use fetch with caching options**
    ```typescript
    // Static data (cached indefinitely)
    const data = await fetch('https://api.example.com/data', {
      cache: 'force-cache' // default
    })
    
    // Revalidate every hour
    const data = await fetch('https://api.example.com/data', {
      next: { revalidate: 3600 }
    })
    
    // Always fresh
    const data = await fetch('https://api.example.com/data', {
      cache: 'no-store'
    })
    ```

21. **MUST use parallel fetching** when possible
    ```typescript
    // Good - parallel
    const [user, posts] = await Promise.all([
      getUser(id),
      getPosts(id)
    ])
    
    // Bad - sequential (unless intentional)
    const user = await getUser(id)
    const posts = await getPosts(id)
    ```

22. **AVOID waterfall requests**
    ```typescript
    // Bad - waterfall
    async function Page() {
      const user = await getUser()
      return <Profile user={user} />
    }
    
    async function Profile({ user }) {
      const posts = await getPosts(user.id) // waits for parent
      // ...
    }
    
    // Good - parallel
    async function Page() {
      const userPromise = getUser()
      const postsPromise = getPosts()
      
      const [user, posts] = await Promise.all([userPromise, postsPromise])
      
      return <Profile user={user} posts={posts} />
    }
    ```

### API Route Rules

23. **MUST use Route Handlers** in App Router
    ```typescript
    // app/api/users/route.ts
    export async function GET(request: Request) {
      const users = await db.user.findMany()
      return Response.json(users)
    }
    
    export async function POST(request: Request) {
      const body = await request.json()
      const user = await db.user.create({ data: body })
      return Response.json(user, { status: 201 })
    }
    ```

24. **MUST validate input** in API routes
    ```typescript
    import { z } from 'zod'
    
    const userSchema = z.object({
      name: z.string().min(1),
      email: z.string().email(),
    })
    
    export async function POST(request: Request) {
      const body = await request.json()
      
      // Validate
      const result = userSchema.safeParse(body)
      if (!result.success) {
        return Response.json(
          { error: result.error },
          { status: 400 }
        )
      }
      
      // Process validated data
      const user = await db.user.create({ data: result.data })
      return Response.json(user)
    }
    ```

25. **MUST handle errors properly** in API routes
    ```typescript
    export async function GET(request: Request) {
      try {
        const data = await db.query()
        return Response.json(data)
      } catch (error) {
        console.error('Database error:', error)
        return Response.json(
          { error: 'Internal server error' },
          { status: 500 }
        )
      }
    }
    ```

### Server Actions Rules

26. **MUST use 'use server'** directive for Server Actions
    ```typescript
    'use server'
    
    import { revalidatePath } from 'next/cache'
    
    export async function createPost(formData: FormData) {
      const title = formData.get('title')
      await db.post.create({ data: { title } })
      revalidatePath('/posts')
    }
    ```

27. **MUST validate input** in Server Actions
    ```typescript
    'use server'
    
    import { z } from 'zod'
    import { revalidatePath } from 'next/cache'
    
    const postSchema = z.object({
      title: z.string().min(1),
      content: z.string(),
    })
    
    export async function createPost(formData: FormData) {
      const data = {
        title: formData.get('title'),
        content: formData.get('content'),
      }
      
      const result = postSchema.safeParse(data)
      if (!result.success) {
        return { error: result.error.flatten() }
      }
      
      await db.post.create({ data: result.data })
      revalidatePath('/posts')
      return { success: true }
    }
    ```

## Testing Rules

28. **MUST use `pnpm new-test`** to generate test files
    ```bash
    pnpm new-test --args true my-feature e2e
    ```

29. **MUST use `retry()` instead of `setTimeout`** for async tests
    ```typescript
    import { retry } from 'next-test-utils'
    
    // Good
    await retry(async () => {
      const text = await browser.elementByCss('p').text()
      expect(text).toBe('expected')
    })
    
    // Bad
    await new Promise(resolve => setTimeout(resolve, 1000))
    const text = await browser.elementByCss('p').text()
    expect(text).toBe('expected')
    ```

30. **DO NOT use `check()`** - it's deprecated, use `retry()` + `expect()`

31. **MUST use real fixture directories** over inline files
    ```typescript
    // Good
    const { next } = nextTestSetup({
      files: __dirname,
    })
    
    // Avoid
    const { next } = nextTestSetup({
      files: {
        'app/page.tsx': `export default function Page() { ... }`,
      },
    })
    ```

32. **MUST rebuild before running tests** after code changes
    ```bash
    pnpm build  # or pnpm --filter=next build
    pnpm test-dev-turbo test/path/to/test.ts
    ```

## Performance Rules

33. **MUST optimize images** with `next/image`
    ```typescript
    import Image from 'next/image'
    
    // Good
    <Image
      src="/photo.jpg"
      alt="Description"
      width={500}
      height={300}
      priority // for above-fold images
    />
    
    // Bad - use img only for external images without optimization needs
    <img src="/photo.jpg" alt="Description" />
    ```

34. **MUST optimize fonts** with `next/font`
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

35. **MUST use dynamic imports** for heavy components
    ```typescript
    import dynamic from 'next/dynamic'
    
    const HeavyComponent = dynamic(() => import('@/components/heavy'), {
      loading: () => <p>Loading...</p>,
      ssr: false, // disable SSR if needed
    })
    ```

36. **MUST define revalidation** for cached data
    ```typescript
    // Page level
    export const revalidate = 3600 // revalidate every hour
    
    // Fetch level
    const data = await fetch('https://api.example.com/data', {
      next: { revalidate: 3600 }
    })
    ```

## Security Rules

37. **MUST validate all user input**
    - Use Zod or similar validation library
    - Validate on server, not just client
    - Sanitize HTML if accepting rich text

38. **MUST use environment variables** for secrets
    ```typescript
    // .env.local
    DATABASE_URL="postgresql://..."
    API_SECRET="..."
    
    // Never commit secrets
    // Add .env.local to .gitignore
    ```

39. **MUST use NEXT_PUBLIC_ prefix** for client-side variables
    ```typescript
    // .env.local
    NEXT_PUBLIC_API_URL="https://api.example.com"
    
    // Can be used in client components
    const apiUrl = process.env.NEXT_PUBLIC_API_URL
    ```

40. **MUST implement authentication** for protected routes
    ```typescript
    // middleware.ts
    import { NextResponse } from 'next/server'
    import type { NextRequest } from 'next/server'
    
    export function middleware(request: NextRequest) {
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

41. **MUST implement authorization** for sensitive operations
    ```typescript
    'use server'
    
    import { auth } from '@/lib/auth'
    
    export async function deletePost(id: string) {
      const session = await auth()
      
      if (!session?.user) {
        throw new Error('Unauthorized')
      }
      
      const post = await db.post.findUnique({ where: { id } })
      
      if (post.authorId !== session.user.id) {
        throw new Error('Forbidden')
      }
      
      await db.post.delete({ where: { id } })
    }
    ```

42. **MUST use CSRF protection** (built-in for Server Actions)
    - Server Actions automatically include CSRF protection
    - For API routes, implement your own CSRF tokens

43. **MUST sanitize database queries**
    ```typescript
    // Good - using Prisma (parameterized)
    const user = await db.user.findUnique({
      where: { id: userId }
    })
    
    // Bad - raw SQL without parameterization
    const user = await db.$queryRaw(
      `SELECT * FROM users WHERE id = ${userId}` // SQL injection risk!
    )
    
    // Good - raw SQL with parameters
    const user = await db.$queryRaw(
      `SELECT * FROM users WHERE id = $1`,
      userId
    )
    ```

## Styling Rules

44. **MUST use CSS Modules or Tailwind** for styling
    ```typescript
    // CSS Modules
    import styles from './page.module.css'
    
    export function Page() {
      return <div className={styles.container}>Content</div>
    }
    
    // Tailwind
    export function Page() {
      return <div className="container mx-auto px-4">Content</div>
    }
    ```

45. **MUST NOT use inline styles** except for dynamic values
    ```typescript
    // Bad
    <div style={{ padding: '20px', margin: '10px' }}>Content</div>
    
    // Good
    <div className="p-5 m-2.5">Content</div>
    
    // Good - dynamic value
    <div style={{ width: `${percentage}%` }}>Content</div>
    ```

46. **MUST support dark mode** if implemented
    ```typescript
    // tailwind.config.js
    module.exports = {
      darkMode: 'class',
      // ...
    }
    
    // Usage
    <div className="bg-white dark:bg-gray-900">Content</div>
    ```

## Git and Version Control Rules

47. **MUST write clear commit messages**
    ```
    feat: add user authentication with NextAuth.js
    fix: resolve hydration error in dashboard
    docs: update API route documentation
    refactor: extract user service logic
    test: add tests for post creation
    perf: optimize image loading on homepage
    ```

48. **MUST NOT commit**:
    - `.env.local` files
    - `node_modules/`
    - `.next/` build output
    - IDE-specific files
    - Temporary files

49. **MUST create focused pull requests**
    - One feature or fix per PR
    - Keep PRs small and reviewable
    - Include tests with code changes
    - Update documentation if needed

50. **MUST NOT force push** to shared branches
    - Use `git push --force-with-lease` if absolutely necessary
    - Never force push to `main` or `canary`

## Documentation Rules

51. **MUST document complex functions** with JSDoc
    ```typescript
    /**
     * Fetches user data with their posts
     * @param userId - The unique identifier of the user
     * @param limit - Maximum number of posts to fetch (default: 10)
     * @returns User object with posts array
     * @throws {Error} If user is not found
     */
    async function getUserWithPosts(
      userId: string,
      limit = 10
    ): Promise<UserWithPosts> {
      // ...
    }
    ```

52. **MUST keep README.md updated**
    - Installation instructions
    - Development setup
    - Environment variables
    - Available scripts
    - Project structure

53. **MUST document breaking changes**
    - In commit messages
    - In CHANGELOG.md
    - In migration guides

## Accessibility Rules

54. **MUST use semantic HTML**
    ```typescript
    // Good
    <nav>
      <ul>
        <li><Link href="/">Home</Link></li>
      </ul>
    </nav>
    
    // Bad
    <div className="nav">
      <div className="list">
        <div><Link href="/">Home</Link></div>
      </div>
    </div>
    ```

55. **MUST add alt text** to images
    ```typescript
    <Image src="/photo.jpg" alt="Person holding a coffee cup" width={500} height={300} />
    ```

56. **MUST ensure keyboard navigation**
    - All interactive elements must be keyboard accessible
    - Visible focus indicators
    - Logical tab order

57. **MUST use ARIA labels** when necessary
    ```typescript
    <button aria-label="Close dialog">
      <XIcon />
    </button>
    ```

## Common Anti-Patterns to AVOID

58. **DON'T fetch data in useEffect** when you can use Server Components
59. **DON'T use getServerSideProps** in new projects (use App Router)
60. **DON'T make Server Components client** unnecessarily
61. **DON'T skip error boundaries**
62. **DON'T skip loading states**
63. **DON'T use `any` type**
64. **DON'T commit console.log statements**
65. **DON'T ignore TypeScript errors**
66. **DON'T use `// @ts-ignore`** without explanation
67. **DON'T create god components** (keep components focused)

## Emergency Procedures

### If Build Fails
1. Check error message carefully
2. Run `pnpm clean` and `pnpm install`
3. Run `pnpm build` again
4. Check for TypeScript errors: `pnpm types`
5. Check for lint errors: `pnpm lint`

### If Tests Fail
1. Ensure latest build: `pnpm build`
2. Run specific test: `pnpm test-dev-turbo path/to/test`
3. Check for unrelated test failures
4. Use `NEXT_SKIP_ISOLATE=1` for faster debugging

### If Performance Degrades
1. Run bundle analyzer
2. Check for unnecessary client components
3. Review caching strategies
4. Optimize images and fonts
5. Check for N+1 query problems

## Rule Compliance

- ✅ **MUST**: Mandatory rule, non-negotiable
- ⚠️ **SHOULD**: Strong recommendation, deviate only with good reason
- 💡 **CONSIDER**: Suggestion, use judgment

When in doubt, follow the official Next.js documentation and existing patterns in the codebase.
