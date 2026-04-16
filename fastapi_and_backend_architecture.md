# FastAPI & Backend Architecture: Complete Guide
**From Basic HTTP to Enterprise Services**

---

## 1. FASTAPI FUNDAMENTALS
**فاسٹ API کی بنیادیں**

### What FastAPI Is

**Simple Explanation**:
- FastAPI is a Python web framework (ویب فریم ورک) for building APIs (انٹرفیسز)
- It's fast (تیز) - built on async (غیر متوالی)
- It's easy to use (استعمال میں آسان) - auto-generates documentation (خودکار دستاویزات بناتا ہے)
- It's modern (جدید) - uses Python 3.6+ async/await syntax (ہم وقت نہ انتظار)

---

### Why Use FastAPI Instead of Flask/Django?

| Feature | Flask | Django | FastAPI |
|---------|-------|--------|---------|
| Async Support | Partial (difficult) | Recent (via async views) | Native (all the way) |
| Speed | Slow | Slower | Fastest |
| Learning Curve | Easy | Medium | Medium |
| Documentation | Manual | Auto (Swagger) | Auto (both Swagger & ReDoc) |
| Type Hints | Optional | Optional | Required (great!) |
| Validation | Manual | Built-in (ORM) | Built-in (Pydantic) |
| Concurrent Requests | Limited | Limited | Excellent |
| Built-in Tools | Minimal | Comprehensive | Good balance |

**Simple Decision Tree**:
```
Need database ORM?        → Django
Need traditional MVC?     → Flask
Need fast async API?      → FastAPI
Need REST with docs?      → FastAPI
Building microservices?   → FastAPI
```

---

### FastAPI Architecture (What Happens Under the Hood)

```
HTTP Request arrives
        ↓
Starlette Router matches path
        ↓
Dependency Injection resolves dependencies
        ↓
Request validation (Pydantic models)
        ↓
Your function executes (async)
        ↓
Response model validation
        ↓
Serialization to JSON
        ↓
HTTP Response sent
```

---

## 2. FASTAPI REQUEST/RESPONSE LIFECYCLE

### The Journey of an HTTP Request

```python
from fastapi import FastAPI, Depends, HTTPException
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str
    price: float

# Example: POST /items/
@app.post("/items/")
async def create_item(item: Item):
    return {"created": item}
```

**What Happens**:

1. **HTTP Request Arrives**
   ```
   POST /items/ HTTP/1.1
   Content-Type: application/json
   
   {"name": "Widget", "price": 9.99}
   ```

2. **Starlette Router Matches Route**
   - Starlette (ASGI framework below FastAPI) matches `/items/` path
   - Identifies the function `create_item`
   - Reads HTTP method (POST)

3. **Pydantic Validation**
   - Request body parsed as JSON
   - Validated against `Item` model:
     ```python
     {
         "name": "Widget",  # str ✓
         "price": 9.99      # float ✓
     }
     ```
   - If validation fails: 422 Unprocessable Entity with error details

4. **Dependency Injection**
   - Resolves any `Depends()` parameters
   - Examples:
     ```python
     def get_current_user(token: str = Header(...)):
         return verify_token(token)
     
     @app.get("/me")
     async def get_me(user = Depends(get_current_user)):
         return user
     ```

5. **Function Execution**
   - Your async function runs
   - Returns response object
   - In our example: `{"created": {"name": "Widget", "price": 9.99}}`

6. **Response Validation & Serialization**
   - Response validated against return type
   - Serialized to JSON
   - ```json
     {"created": {"name": "Widget", "price": 9.99}}
     ```

7. **HTTP Response Sent**
   - Status code: 200 (default)
   - Headers: `Content-Type: application/json`
   - Body: JSON response

---

### Dependency Injection in FastAPI

**What It Is**:
A way to declare dependencies that FastAPI automatically resolves.

**Example**:
```python
from fastapi import FastAPI, Depends, HTTPException
from sqlalchemy.orm import Session

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

def get_current_user(token: str = Header(...), db: Session = Depends(get_db)):
    user = db.query(User).filter(User.token == token).first()
    if not user:
        raise HTTPException(status_code=401, detail="Unauthorized")
    return user

@app.get("/items/")
async def get_items(user = Depends(get_current_user), db: Session = Depends(get_db)):
    # user and db are automatically injected
    items = db.query(Item).filter(Item.user_id == user.id).all()
    return items
```

**What FastAPI Does**:
1. Sees `Depends(get_current_user)` parameter
2. Calls `get_current_user()` first
3. Passes result to your function
4. Caches result (dependency called once per request)

**Benefits**:
- Reusable dependencies across routes
- Automatic parameter injection
- Easy testing (mock dependencies)
- Clear dependency graph

---

### Middleware & Request/Response Hooks

```python
from fastapi import FastAPI, Request
import time
from datetime import datetime

app = FastAPI()

# Middleware runs before and after all requests
@app.middleware("http")
async def add_process_time_header(request: Request, call_next):
    start_time = time.time()
    
    # Request comes in
    print(f"[{datetime.now()}] {request.method} {request.url.path}")
    
    # Your route handler executes here
    response = await call_next(request)
    
    # Modify response
    process_time = time.time() - start_time
    response.headers["X-Process-Time"] = str(process_time)
    
    print(f"Response time: {process_time:.2f}s")
    
    return response

@app.get("/items/")
async def get_items():
    # Middleware wraps this
    return {"items": [...]}

# Request flow:
# Incoming Request → Middleware (before) → Route Handler → Middleware (after) → Response
```

---

## 3. REAL-WORLD FASTAPI EXAMPLE: LICENSE VERIFICATION API

**Based on your Driving License project, here's how I'd design it in FastAPI**:

```python
from fastapi import FastAPI, HTTPException, Depends, Query
from pydantic import BaseModel, Field
from sqlalchemy import create_engine, Column, String, Date, Integer
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker, Session
from typing import Optional
from datetime import date

# ============ DATABASE SETUP ============
DATABASE_URL = "sqlite:///./license.db"
engine = create_engine(DATABASE_URL)
SessionLocal = sessionmaker(bind=engine)
Base = declarative_base()

# ============ DATABASE MODELS ============
class LicenseRecord(Base):
    __tablename__ = "licenses"
    
    id = Column(Integer, primary_key=True)
    cnic = Column(String, unique=True, index=True)
    name = Column(String)
    license_number = Column(String, unique=True, index=True)
    license_expiry_date = Column(Date)
    gender = Column(String)
    blood_group = Column(String)
    passport_number = Column(String, nullable=True)

Base.metadata.create_all(bind=engine)

# ============ PYDANTIC MODELS (for validation) ============
class LicenseCreate(BaseModel):
    cnic: str = Field(..., min_length=13, max_length=13)
    name: str
    license_number: str
    license_expiry_date: date
    gender: str
    blood_group: str
    passport_number: Optional[str] = None

class LicenseResponse(BaseModel):
    id: int
    cnic: str
    name: str
    license_number: str
    license_expiry_date: date
    
    class Config:
        from_attributes = True  # Read from ORM models

class VerificationResult(BaseModel):
    is_valid: bool
    cnic: str
    name: str
    license_number: str
    expiry_date: date
    is_expired: bool
    message: str

# ============ FASTAPI APP ============
app = FastAPI(
    title="License Verification API",
    description="API for verifying driving licenses",
    version="1.0.0"
)

# ============ DEPENDENCY: DATABASE SESSION ============
def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()

# ============ ROUTES ============

@app.post("/licenses/", response_model=LicenseResponse, status_code=201)
async def create_license(
    license_data: LicenseCreate,
    db: Session = Depends(get_db)
):
    """Create a new license record"""
    
    # Check if already exists
    existing = db.query(LicenseRecord).filter(
        LicenseRecord.cnic == license_data.cnic
    ).first()
    
    if existing:
        raise HTTPException(status_code=400, detail="License already exists")
    
    # Create new record
    new_license = LicenseRecord(**license_data.dict())
    db.add(new_license)
    db.commit()
    db.refresh(new_license)
    
    return new_license

@app.get("/licenses/{cnic}", response_model=LicenseResponse)
async def get_license(
    cnic: str,
    db: Session = Depends(get_db)
):
    """Get license by CNIC"""
    
    license = db.query(LicenseRecord).filter(
        LicenseRecord.cnic == cnic
    ).first()
    
    if not license:
        raise HTTPException(status_code=404, detail="License not found")
    
    return license

@app.post("/licenses/verify/", response_model=VerificationResult)
async def verify_license(
    cnic: str = Query(..., min_length=13, max_length=13),
    db: Session = Depends(get_db)
):
    """Verify if a license is valid and not expired"""
    
    from datetime import datetime
    
    license = db.query(LicenseRecord).filter(
        LicenseRecord.cnic == cnic
    ).first()
    
    if not license:
        return VerificationResult(
            is_valid=False,
            cnic=cnic,
            name="Unknown",
            license_number="Unknown",
            expiry_date=date.today(),
            is_expired=False,
            message="License not found in system"
        )
    
    is_expired = license.license_expiry_date < date.today()
    
    return VerificationResult(
        is_valid=not is_expired,
        cnic=license.cnic,
        name=license.name,
        license_number=license.license_number,
        expiry_date=license.license_expiry_date,
        is_expired=is_expired,
        message="License is valid" if not is_expired else "License has expired"
    )

@app.get("/licenses/", response_model=list[LicenseResponse])
async def list_licenses(
    skip: int = 0,
    limit: int = 10,
    db: Session = Depends(get_db)
):
    """List all licenses with pagination"""
    licenses = db.query(LicenseRecord).offset(skip).limit(limit).all()
    return licenses

# ============ AUTO-GENERATED DOCUMENTATION ============
# Available at:
# http://localhost:8000/docs (Swagger UI)
# http://localhost:8000/redoc (ReDoc)
```

**Key FastAPI Features Used**:
1. **Type Hints**: `cnic: str` automatically validates input
2. **Pydantic Models**: Automatic validation and serialization
3. **Dependency Injection**: `Depends(get_db)` manages database sessions
4. **HTTP Status Codes**: 201 for creation, 404 for not found
5. **Auto Documentation**: Swagger UI at `/docs`
6. **Async**: `async def` for non-blocking operations

---

## 4. REST API DESIGN BEST PRACTICES

### Resource-Oriented Design

```python
# Bad: Action-based URLs
GET /api/get_users
POST /api/create_user
PUT /api/update_user
DELETE /api/remove_user

# Good: Resource-based URLs
GET /api/users           # List all
POST /api/users          # Create
GET /api/users/{id}      # Get one
PUT /api/users/{id}      # Update
DELETE /api/users/{id}   # Delete
```

**FastAPI Implementation**:
```python
# Users resource
@app.get("/users", response_model=list[UserResponse])
async def list_users(db: Session = Depends(get_db)):
    return db.query(User).all()

@app.post("/users", response_model=UserResponse, status_code=201)
async def create_user(user: UserCreate, db: Session = Depends(get_db)):
    new_user = User(**user.dict())
    db.add(new_user)
    db.commit()
    db.refresh(new_user)
    return new_user

@app.get("/users/{user_id}", response_model=UserResponse)
async def get_user(user_id: int, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    return user

@app.put("/users/{user_id}", response_model=UserResponse)
async def update_user(user_id: int, user_update: UserUpdate, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    
    for key, value in user_update.dict(exclude_unset=True).items():
        setattr(user, key, value)
    
    db.commit()
    db.refresh(user)
    return user

@app.delete("/users/{user_id}", status_code=204)
async def delete_user(user_id: int, db: Session = Depends(get_db)):
    user = db.query(User).filter(User.id == user_id).first()
    if not user:
        raise HTTPException(status_code=404, detail="User not found")
    
    db.delete(user)
    db.commit()
```

---

### HTTP Status Codes

```python
# Success (2xx)
200 OK              # Request succeeded
201 Created         # Resource created
204 No Content      # Successful, no body

# Client Error (4xx)
400 Bad Request     # Invalid input
401 Unauthorized    # Not authenticated
403 Forbidden       # Not authorized (authenticated but no permission)
404 Not Found       # Resource doesn't exist
409 Conflict        # Request conflicts with current state
422 Unprocessable   # Validation failed

# Server Error (5xx)
500 Internal Error  # Server error
503 Unavailable     # Service temporarily down
```

**FastAPI Example**:
```python
@app.get("/licenses/{cnic}", response_model=LicenseResponse)
async def get_license(cnic: str, db: Session = Depends(get_db)):
    license = db.query(LicenseRecord).filter(
        LicenseRecord.cnic == cnic
    ).first()
    
    if not license:
        raise HTTPException(
            status_code=404,
            detail="License not found"
        )
    
    return license  # Returns 200 OK by default
```

---

### Pagination

```python
from typing import Optional
from sqlalchemy import func

@app.get("/items/")
async def list_items(
    skip: int = 0,
    limit: int = 10,
    db: Session = Depends(get_db)
):
    """
    Get paginated items
    
    - **skip**: Number of items to skip (default 0)
    - **limit**: Maximum items to return (default 10, max 100)
    """
    
    if limit > 100:
        limit = 100
    
    total = db.query(func.count(Item.id)).scalar()
    items = db.query(Item).offset(skip).limit(limit).all()
    
    return {
        "total": total,
        "skip": skip,
        "limit": limit,
        "items": items
    }

# Usage:
# GET /items?skip=0&limit=10
# GET /items?skip=10&limit=10
# GET /items?skip=20&limit=10
```

---

### Filtering & Sorting

```python
@app.get("/licenses/")
async def list_licenses(
    gender: Optional[str] = None,
    blood_group: Optional[str] = None,
    sort_by: str = "name",
    order: str = "asc",
    db: Session = Depends(get_db)
):
    """Filter and sort licenses"""
    
    query = db.query(LicenseRecord)
    
    # Filtering
    if gender:
        query = query.filter(LicenseRecord.gender == gender)
    if blood_group:
        query = query.filter(LicenseRecord.blood_group == blood_group)
    
    # Sorting
    if sort_by == "name":
        if order == "asc":
            query = query.order_by(LicenseRecord.name)
        else:
            query = query.order_by(LicenseRecord.name.desc())
    elif sort_by == "expiry_date":
        if order == "asc":
            query = query.order_by(LicenseRecord.license_expiry_date)
        else:
            query = query.order_by(LicenseRecord.license_expiry_date.desc())
    
    return query.all()

# Usage:
# GET /licenses?gender=M&blood_group=O+&sort_by=name&order=desc
```

---

## 5. INTERVIEW QUESTIONS: FASTAPI & BACKEND

### Question 1: "Why did you choose FastAPI for this project?"

**Simple Answer**:
"FastAPI provides fast async support, automatic API documentation, and excellent performance. It's ideal for building scalable REST APIs with concurrent request handling."

**Professional Answer**:
"I chose FastAPI because:

1. **Async-First**: Built on Starlette (ASGI), all endpoints are async-capable by default
2. **Performance**: Comparable to Node.js, much faster than Django for I/O operations
3. **Type Safety**: Enforces type hints, making code more reliable
4. **Automatic Validation**: Pydantic models handle all input validation
5. **Auto-Documentation**: Swagger UI and ReDoc generated automatically
6. **Modern Python**: Uses Python 3.6+ features (async/await, type hints)

Compared to alternatives:
- **Django**: Heavier, better for traditional monoliths with ORM, not async-first
- **Flask**: Simpler but requires manual validation and documentation
- **FastAPI**: Sweet spot for APIs - powerful, fast, and modern

For my use cases (microservices, APIs, concurrent processing), FastAPI was the natural choice."

**Conversational Answer**:
"So FastAPI is really built for modern Python. It's async by default, has automatic validation through Pydantic, and it auto-generates your API documentation. That's a huge time-saver compared to Flask where you'd write documentation manually or Django which is more heavy-weight.

The async aspect is important too - in my API work, I handle multiple concurrent requests. FastAPI makes that trivial. Under the hood, it's built on Starlette which is an ASGI framework, so it handles concurrency naturally."

---

### Question 2: "How would you design a scalable FastAPI service?"

**Answer Structure**:
```
1. Architecture Layer (what goes where)
2. Database Layer (how to handle data)
3. Caching Layer (reduce repeated queries)
4. Background Tasks (async work)
5. Monitoring & Logging
6. Deployment Considerations
```

**Detailed Answer**:
```python
# Directory Structure
project/
├── main.py              # FastAPI app instance
├── core/
│   ├── config.py       # Configuration (env vars, secrets)
│   └── security.py     # Authentication, authorization
├── db/
│   ├── base.py         # SQLAlchemy base
│   ├── session.py      # Database connection
│   └── models.py       # ORM models
├── models/
│   └── schemas.py      # Pydantic schemas (validation)
├── api/
│   ├── v1/
│   │   ├── endpoints/
│   │   │   ├── items.py
│   │   │   ├── users.py
│   │   │   └── licenses.py
│   │   └── api.py      # Route aggregation
│   └── dependencies.py # Shared dependencies
├── services/           # Business logic
│   ├── license_service.py
│   └── user_service.py
├── workers/            # Background tasks
│   └── celery_tasks.py
└── requirements.txt
```

**main.py - App Setup**:
```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from api.v1.api import api_router
from core.config import settings

app = FastAPI(
    title="License Verification API",
    version="1.0.0"
)

# Middleware
app.add_middleware(GZipMiddleware, minimum_size=1000)
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS,
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Routes
app.include_router(api_router, prefix="/api/v1")

# Health check
@app.get("/health")
async def health_check():
    return {"status": "healthy"}
```

**api/v1/endpoints/licenses.py - Routes**:
```python
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from db.session import get_db
from models.schemas import LicenseCreate, LicenseResponse
from services.license_service import LicenseService

router = APIRouter(prefix="/licenses", tags=["licenses"])

@router.post("/", response_model=LicenseResponse, status_code=201)
async def create_license(
    license_data: LicenseCreate,
    db: Session = Depends(get_db)
):
    service = LicenseService(db)
    return service.create_license(license_data)

@router.get("/{cnic}", response_model=LicenseResponse)
async def get_license(
    cnic: str,
    db: Session = Depends(get_db)
):
    service = LicenseService(db)
    license = service.get_license_by_cnic(cnic)
    if not license:
        raise HTTPException(status_code=404, detail="License not found")
    return license

@router.post("/verify/")
async def verify_license(
    cnic: str,
    db: Session = Depends(get_db)
):
    service = LicenseService(db)
    return service.verify_license(cnic)
```

**services/license_service.py - Business Logic**:
```python
from sqlalchemy.orm import Session
from datetime import date
from db.models import LicenseRecord

class LicenseService:
    def __init__(self, db: Session):
        self.db = db
    
    def create_license(self, license_data):
        existing = self.db.query(LicenseRecord).filter(
            LicenseRecord.cnic == license_data.cnic
        ).first()
        
        if existing:
            raise ValueError("License already exists")
        
        new_license = LicenseRecord(**license_data.dict())
        self.db.add(new_license)
        self.db.commit()
        self.db.refresh(new_license)
        return new_license
    
    def get_license_by_cnic(self, cnic: str):
        return self.db.query(LicenseRecord).filter(
            LicenseRecord.cnic == cnic
        ).first()
    
    def verify_license(self, cnic: str):
        license = self.get_license_by_cnic(cnic)
        if not license:
            return {"valid": False, "reason": "Not found"}
        
        is_expired = license.license_expiry_date < date.today()
        return {
            "valid": not is_expired,
            "name": license.name,
            "expiry_date": license.license_expiry_date,
            "is_expired": is_expired
        }
```

**Scalability Considerations**:

1. **Database**: Use connection pooling
2. **Caching**: Redis for frequently accessed data
3. **Background Tasks**: Celery for long-running operations
4. **API Versioning**: Support multiple versions (/api/v1, /api/v2)
5. **Monitoring**: Logging, metrics, error tracking
6. **Rate Limiting**: Prevent abuse
7. **Authentication**: JWT tokens with proper security
```

---

## Summary: FastAPI Interview Checklist

Before your interview, be prepared to explain:

- [ ] FastAPI request/response lifecycle
- [ ] Dependency injection system
- [ ] Pydantic validation
- [ ] REST API best practices
- [ ] HTTP status codes
- [ ] Pagination and filtering
- [ ] Authentication patterns (JWT)
- [ ] Async/await usage
- [ ] Project structure
- [ ] Scaling strategies

**Next Section**: REST API & System Design
