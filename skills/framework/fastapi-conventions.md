# Skill: FastAPI Conventions

## When to read this
Read before creating routes, models, dependencies, or middleware in this FastAPI project.

## Route structure
```python
# Group related routes with APIRouter
router = APIRouter(prefix="/users", tags=["users"])

@router.get("/{user_id}", response_model=UserResponse)
async def get_user(
    user_id: str,
    db: AsyncSession = Depends(get_db),
    current_user: User = Depends(get_current_user),
) -> UserResponse:
    user = await user_service.get_by_id(db, user_id)
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return UserResponse.model_validate(user)
```

## Pydantic models
```python
# Separate request / response / DB models
class UserCreate(BaseModel):      # input validation
    email: EmailStr
    name: str = Field(min_length=1, max_length=100)

class UserResponse(BaseModel):    # output serialization
    id: str
    email: str
    model_config = ConfigDict(from_attributes=True)

class UserDB(Base):               # SQLAlchemy ORM model — never return directly
    __tablename__ = "users"
```

## Dependency injection
```python
# Database session
async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with SessionLocal() as session:
        yield session

# Auth guard
async def get_current_user(token: str = Depends(oauth2_scheme)) -> User: ...
```

## Error handling
```python
# Use HTTPException for client errors
raise HTTPException(status_code=422, detail="Invalid input")

# Register exception handlers for domain errors
@app.exception_handler(DomainError)
async def domain_error_handler(request: Request, exc: DomainError):
    return JSONResponse(status_code=400, content={"detail": str(exc)})
```

## Never do
1. Return ORM model objects directly — always use a Pydantic response model
2. Put business logic inside route handlers — delegate to service layer
3. Use `response_model=None` to skip validation — model the response properly
4. Access `request.body()` after a Pydantic model has already consumed it
5. Use synchronous blocking calls inside `async def` routes — use `run_in_executor` or make it `def`
