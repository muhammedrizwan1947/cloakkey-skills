# Skill: Next.js Conventions

## When to read this
Read before creating pages, layouts, server actions, or data fetching in this Next.js App Router project.

## App Router fundamentals
- Every folder in `app/` is a route segment — `page.tsx` renders the segment
- `layout.tsx` wraps all children — use for persistent UI (nav, sidebar)
- `loading.tsx` = automatic Suspense boundary for that segment
- `error.tsx` = error boundary — must be a Client Component
- `not-found.tsx` = 404 for that segment

## Server vs Client Components
```tsx
// Default: Server Component — no 'use client', runs on server only
// Use for: data fetching, DB access, heavy computation, sensitive env vars

// Client Component — add 'use client' at top
'use client'
// Use for: event handlers, useState, useEffect, browser APIs

// Pattern: push 'use client' as deep as possible
// ❌ Make entire page client for one interactive button
// ✅ Extract the button as a Client Component, keep page as Server Component
```

## Data fetching
```tsx
// Server Component — fetch directly, Next.js dedupes automatically
async function Page({ params }: { params: { id: string } }) {
  const data = await db.query(params.id)  // runs on server
  return <View data={data} />
}

// Server Actions — mutate from Client Components
'use server'
async function updateUser(formData: FormData) {
  await db.update(...)
  revalidatePath('/users')
}
```

## Caching
- `fetch()` is cached by default — use `{ cache: 'no-store' }` for dynamic data
- `revalidatePath('/path')` and `revalidateTag('tag')` for on-demand revalidation
- `unstable_cache` for non-fetch data sources (DB queries)

## Route handlers
```tsx
// app/api/users/route.ts
export async function GET(request: Request) {
  return Response.json({ users: await getUsers() })
}
```

## Never do
1. Fetch data in a Client Component with `useEffect` when a Server Component can do it
2. Pass non-serializable objects (functions, class instances) from Server to Client Component
3. Use `getServerSideProps` or `getStaticProps` — those are Pages Router only
4. Import server-only code (DB clients, secrets) into Client Components
5. Use `router.push()` after a Server Action — use `redirect()` from `next/navigation` instead
