# Skill: Express Patterns

## When to read this
Read before adding routes, middleware, or error handlers to this Express project.

## Route structure
```typescript
// Group with Router — one file per resource
const router = Router()

router.get('/:id', authenticate, async (req: Request, res: Response, next: NextFunction) => {
  try {
    const user = await userService.findById(req.params.id)
    if (!user) return res.status(404).json({ error: 'Not found' })
    res.json(user)
  } catch (err) {
    next(err)  // always pass to error middleware
  }
})

export default router
```

## Middleware order (matters)
```typescript
app.use(helmet())           // security headers first
app.use(cors(corsOptions))
app.use(express.json())
app.use('/api', router)     // routes
app.use(errorHandler)       // error middleware last — 4 params
```

## Error middleware
```typescript
// Must have exactly 4 parameters
function errorHandler(err: Error, req: Request, res: Response, next: NextFunction) {
  const status = err instanceof AppError ? err.statusCode : 500
  res.status(status).json({ error: err.message })
}
```

## Async wrapper (avoid try/catch boilerplate)
```typescript
const asyncHandler = (fn: RequestHandler): RequestHandler =>
  (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next)

router.get('/', asyncHandler(async (req, res) => {
  const data = await service.getAll()
  res.json(data)
}))
```

## Never do
1. Put business logic inside route handlers — use service layer
2. Call `res.json()` after `next(err)` — pick one path
3. Forget `next` as the 4th parameter on error middleware — Express won't treat it as an error handler
4. Use synchronous `fs` calls inside request handlers — use async versions
5. Return sensitive stack traces in production error responses
