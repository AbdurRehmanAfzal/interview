# Django & Databases: Complete Guide for PwC Interview
**Enterprise Backend Architecture with Django & Database Design**

---

## TABLE OF CONTENTS

1. Django Fundamentals (vs FastAPI)
2. ORM & Query Optimization
3. Database Design for Enterprise
4. Connection to GenAI Systems
5. Real Project Examples
6. Interview Questions & Answers
7. System Design Patterns

---

## 1. DJANGO FUNDAMENTALS

### Django vs FastAPI: When to Use What

**Simple Explanation**:
- **FastAPI**: Small, fast APIs. No database ORM. Great for microservices.
- **Django**: Full-featured framework. Has built-in database ORM. Great for monolithic apps.
- **For PwC**: Both valuable. Know when to pick each.

**Professional Comparison**:

| Aspect | FastAPI | Django |
|--------|---------|--------|
| **Architecture** | Minimal, micro-focused | Batteries-included monolith |
| **Database ORM** | None (use SQLAlchemy, Tortoise) | Built-in Django ORM |
| **Authentication** | Manual (JWT tokens) | Built-in auth system |
| **Admin Panel** | None built-in | Excellent auto-generated admin |
| **Migration System** | None (use Alembic) | Built-in migrations |
| **Async Support** | Native, whole framework | Added recently (async views) |
| **Learning Curve** | Medium (must know async) | Medium (more to learn) |
| **Production Maturity** | Growing, modern | Battle-tested, 15+ years |
| **Enterprise Use** | Emerging | Established |

**Decision Tree**:
```
Do you need:
  - Full-featured admin panel?           → Django
  - Built-in user authentication?        → Django
  - ORM with migrations?                 → Django
  - Monolithic application?              → Django
  - Fast, minimal async API?             → FastAPI
  - Microservice architecture?           → FastAPI
  - Real-time processing?                → FastAPI
  - Multiple services/APIs?              → FastAPI
```

---

### Why You Used Django in Your Projects

**Your Project**: Driving License Verification System

**Project Context**:
- API for validating driver documents
- Multiple user roles (admin, inspector, citizen)
- Need to store results in database
- Admin panel for reviewing submissions
- Authentication required

**Why Django Was Right**:
1. **Built-in Auth**: User roles (admin, inspector, citizen) handled by Django
2. **ORM**: Store license data, validation results in database
3. **Admin Panel**: Inspectors review submissions through admin interface
4. **Migrations**: Database schema evolved as requirements changed
5. **Monolithic**: All in one place - easier to maintain

**Code Example from Your Project**:
```python
# models.py
from django.db import models
from django.contrib.auth.models import User

class DrivingLicense(models.Model):
    VALIDATION_CHOICES = [
        ('pending', 'Pending Review'),
        ('approved', 'Approved'),
        ('rejected', 'Rejected'),
    ]
    
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    license_number = models.CharField(max_length=50, unique=True)
    document_image = models.ImageField(upload_to='licenses/')
    validation_status = models.CharField(
        max_length=20, 
        choices=VALIDATION_CHOICES, 
        default='pending'
    )
    extracted_data = models.JSONField(null=True)  # From OCR/AI
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    
    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['user', 'validation_status']),
            models.Index(fields=['license_number']),
        ]
    
    def __str__(self):
        return f"{self.license_number} - {self.validation_status}"

# views.py (Django REST Framework)
from rest_framework import viewsets
from rest_framework.decorators import action
from rest_framework.response import Response

class DrivingLicenseViewSet(viewsets.ModelViewSet):
    queryset = DrivingLicense.objects.all()
    serializer_class = DrivingLicenseSerializer
    permission_classes = [IsAuthenticated]
    
    def get_queryset(self):
        # Users see only their own licenses
        if self.request.user.is_staff:
            return DrivingLicense.objects.all()
        return DrivingLicense.objects.filter(user=self.request.user)
    
    @action(detail=True, methods=['post'])
    def approve(self, request, pk=None):
        license = self.get_object()
        license.validation_status = 'approved'
        license.save()
        return Response({'status': 'approved'})
```

---

### Django Request Lifecycle vs FastAPI

**FastAPI Lifecycle** (from fastapi_and_backend_architecture.md):
```
HTTP Request
    ↓
Starlette Router
    ↓
Dependency Injection
    ↓
Pydantic Validation
    ↓
Your async function
    ↓
Response
```

**Django Lifecycle**:
```
HTTP Request
    ↓
WSGI Server (Gunicorn)
    ↓
Django URLRouter
    ↓
Middleware (authentication, CORS, etc.)
    ↓
View function/class
    ↓
ORM Query (if needed)
    ↓
Database Response
    ↓
Serializer (DRF)
    ↓
Response
```

**Key Difference**:
- FastAPI: Async by default, stateless
- Django: Synchronous by default (can be async), stateful (sessions)

---

## 2. DJANGO ORM & QUERY OPTIMIZATION

### Understanding Django ORM

**Simple Explanation**:
The ORM (Object-Relational Mapping) lets you write Python code instead of SQL. Django translates your Python code to SQL automatically.

**Example**:
```python
# Python (Django ORM)
licenses = DrivingLicense.objects.filter(validation_status='approved')

# Translates to SQL
SELECT * FROM driving_license WHERE validation_status = 'approved';
```

**Professional Explanation**:

Django ORM provides:
1. **Query Interface**: Write Python instead of SQL
2. **Type Safety**: Models define schema upfront
3. **Migrations**: Track schema changes
4. **Relationships**: ForeignKey, ManyToMany handled automatically
5. **Queryset API**: Lazy evaluation, chainable queries

---

### Common ORM Patterns for Your Projects

#### Pattern 1: Foreign Keys (One-to-Many)

```python
# Your Driving License project
class LicenseInspector(models.Model):
    user = models.OneToOneField(User, on_delete=models.CASCADE)
    badge_number = models.CharField(max_length=20, unique=True)
    department = models.CharField(max_length=100)

class InspectionReport(models.Model):
    license = models.ForeignKey(
        DrivingLicense, 
        on_delete=models.CASCADE,
        related_name='inspection_reports'  # Access via license.inspection_reports.all()
    )
    inspector = models.ForeignKey(
        LicenseInspector,
        on_delete=models.SET_NULL,
        null=True
    )
    findings = models.TextField()
    created_at = models.DateTimeField(auto_now_add=True)

# Usage
report = InspectionReport.objects.create(
    license=license_obj,
    inspector=inspector_obj,
    findings="Document authentic"
)

# Accessing related objects
license = DrivingLicense.objects.get(id=1)
all_reports = license.inspection_reports.all()  # Related_name magic!
```

#### Pattern 2: Many-to-Many

```python
class Regulation(models.Model):
    name = models.CharField(max_length=100)  # e.g., "Federal Safety Code"
    code = models.CharField(max_length=50, unique=True)

class ComplianceAudit(models.Model):
    # A single audit can check multiple regulations
    # A regulation can be checked in multiple audits
    regulations = models.ManyToManyField(Regulation)
    audit_date = models.DateField()
    findings = models.TextField()

# Usage
audit = ComplianceAudit.objects.create(audit_date='2026-04-15')
audit.regulations.add(regulation1, regulation2)

# Querying
audits_checking_federal = ComplianceAudit.objects.filter(
    regulations__code='FSC'
).distinct()
```

#### Pattern 3: JSONField (For Extracted AI Data)

```python
class DocumentAnalysis(models.Model):
    # For News App AI assistant - extracted structured data
    document = models.ForeignKey('Document', on_delete=models.CASCADE)
    
    # Store AI extraction results
    extracted_data = models.JSONField(default=dict)  
    # Example: {"title": "...", "author": "...", "entities": [...]}
    
    embeddings = models.JSONField(default=dict)  
    # For RAG: {"chunk_1": [...vector...], "chunk_2": [...vector...]}
    
    metadata = models.JSONField(default=dict)

# Usage
analysis = DocumentAnalysis.objects.create(
    document=doc,
    extracted_data={
        'title': 'Breaking News',
        'summary': 'Key points...',
        'sentiment': 'positive',
        'entities': ['person1', 'org1']
    }
)

# Querying JSON
important_docs = DocumentAnalysis.objects.filter(
    extracted_data__sentiment='negative'
)
```

---

### Query Optimization: The N+1 Problem

**Problem**:
```python
# SLOW: N+1 queries
licenses = DrivingLicense.objects.all()[:100]
for license in licenses:
    print(license.user.name)  # 100 extra queries!
# Total: 1 query (licenses) + 100 queries (users) = 101 queries!
```

**Solution 1: select_related() (One-to-One, ForeignKey)**
```python
# FAST: 2 queries
licenses = DrivingLicense.objects.select_related('user').all()[:100]
for license in licenses:
    print(license.user.name)  # No extra query! (user already loaded)
# Total: 2 queries
```

**Solution 2: prefetch_related() (Many-to-One, Many-to-Many)**
```python
# SLOW: N+1 problem
audits = ComplianceAudit.objects.all()
for audit in audits:
    regs = audit.regulations.all()  # Query for each audit!

# FAST: prefetch_related
audits = ComplianceAudit.objects.prefetch_related('regulations').all()
for audit in audits:
    regs = audit.regulations.all()  # Already loaded in memory
```

**Solution 3: only() and defer() (Select specific fields)**
```python
# SLOW: Load all fields
licenses = DrivingLicense.objects.all()

# FAST: Load only needed fields
licenses = DrivingLicense.objects.only('id', 'license_number', 'user_id')
```

**Interview Answer - Why This Matters for PwC**:
```
"When you're processing millions of documents or audits, 
query optimization is critical. The difference between 
2 queries and 1,000,000 queries is the difference between 
finishing in 1 second vs. 10 minutes.

I use select_related() for foreign keys and one-to-one fields, 
prefetch_related() for many-to-one and many-to-many relationships, 
and only() to fetch just the fields I need.

In one project, I reduced API response time from 3 seconds to 
200ms by fixing N+1 query issues with prefetch_related()."
```

---

### Queryset API Patterns

**Lazy Evaluation**:
```python
# This doesn't hit the database yet - queryset is lazy
query = DrivingLicense.objects.filter(validation_status='approved')

# Database query happens here
for license in query:  # Iteration forces evaluation
    print(license)

# Or here
list(query)  # Conversion forces evaluation
```

**Chaining Filters**:
```python
# All of these are combined into ONE query
licenses = (DrivingLicense.objects
    .filter(validation_status='approved')
    .filter(created_at__year=2026)
    .select_related('user')
    .order_by('-created_at')
    [:10])  # Limit

# Single SQL query with WHERE, JOIN, ORDER BY, LIMIT
```

**Aggregation**:
```python
from django.db.models import Count, Q, Avg, Sum

# Count by status
stats = (DrivingLicense.objects
    .values('validation_status')
    .annotate(count=Count('id')))
# Result: [
#   {'validation_status': 'approved', 'count': 1250},
#   {'validation_status': 'pending', 'count': 340},
#   {'validation_status': 'rejected', 'count': 89}
# ]

# Complex queries
recent_approved = (DrivingLicense.objects
    .filter(created_at__year=2026)
    .filter(validation_status='approved')
    .count())

# Conditional logic
Q_objects = Q(validation_status='approved') | Q(user__is_staff=True)
mixed_licenses = DrivingLicense.objects.filter(Q_objects)
```

---

## 3. DATABASE DESIGN FOR ENTERPRISE (PwC Context)

### Schema Design Principles

**Principle 1: Normalization**
```
Normal Forms (from least to most normalized):

1NF: No repeating groups
    ❌ Bad: One field has comma-separated values
       Document { content: "apple,orange,banana" }
    ✅ Good: Separate table for items
       DocumentItems { document_id, item }

2NF: No partial dependencies
    ❌ Bad: Student { id, name, course_id, course_name }
           (course_name depends on course_id, not student id)
    ✅ Good: Separate tables
       Student { id, name, course_id }
       Course { id, name }

3NF: No transitive dependencies
    ❌ Bad: Employee { id, name, dept_id, dept_manager_id, manager_name }
           (manager_name depends on manager_id, not employee id)
    ✅ Good: Separate tables
```

**For Your Projects**:
```python
# WRONG: Mixing concerns
class ComplianceDocument(models.Model):
    content = models.TextField()
    entity_types = models.CharField(max_length=500)  # "PERSON,COMPANY,DATE"
    entity_values = models.CharField(max_length=500)  # "John,Acme,2026-01-01"

# RIGHT: Properly normalized
class ComplianceDocument(models.Model):
    content = models.TextField()
    processed_date = models.DateTimeField()

class ExtractedEntity(models.Model):
    document = models.ForeignKey(ComplianceDocument, on_delete=models.CASCADE)
    entity_type = models.CharField(max_length=50)  # "PERSON", "COMPANY", "DATE"
    entity_value = models.CharField(max_length=500)
    confidence = models.FloatField()  # AI confidence score
```

**Principle 2: Indexing Strategy**

```python
class AuditLog(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    action = models.CharField(max_length=100)
    document = models.ForeignKey(Document, on_delete=models.CASCADE)
    timestamp = models.DateTimeField(auto_now_add=True)
    result = models.CharField(max_length=50)  # "success", "failed"
    
    class Meta:
        indexes = [
            # Single field indexes
            models.Index(fields=['timestamp']),  # For time-range queries
            models.Index(fields=['user']),       # For user audits
            
            # Composite indexes (most important!)
            models.Index(fields=['user', 'timestamp']),  # Find user actions in timeframe
            models.Index(fields=['document', 'action']),  # Find actions on document
            
            # For ordering
            models.Index(fields=['-timestamp']),  # Recent first
        ]
        # Unique index
        constraints = [
            models.UniqueConstraint(fields=['document', 'user', 'timestamp'],
                                  name='unique_audit_entry')
        ]

# Queries that use indexes efficiently:
# ✅ Fast: Uses index on (user, timestamp)
AuditLog.objects.filter(user=user).filter(timestamp__gte=start_date)

# ✅ Fast: Uses index on document, action
AuditLog.objects.filter(document=doc, action='review')

# ❌ Slow: No index on (action, result)
# Don't index low-cardinality fields like result
AuditLog.objects.filter(result='success')
```

**Principle 3: Data Type Selection**

```python
class DocumentMetrics(models.Model):
    # RIGHT data types matter for PwC-scale data
    
    # Don't use: CharField(max_length=10000)
    # Use: TextField() - optimized for large text
    content = models.TextField()
    
    # Don't use: DecimalField(decimal_places=10)
    # Use: DecimalField(decimal_places=2) for money
    amount = models.DecimalField(max_digits=12, decimal_places=2)
    
    # Don't use: CharField for numbers
    # Use: IntegerField, BigIntegerField
    document_count = models.BigIntegerField()  # Can be > 2B
    
    # Don't use: StringField for JSON
    # Use: JSONField (native in Django 3.1+)
    metadata = models.JSONField()
    
    # Don't use: DateTime for dates only
    # Use: DateField when time not needed
    audit_date = models.DateField()
    
    # For timestamps, always use auto_now_add
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
```

---

### Migrations: Handling Schema Changes in Production

**Simple Explanation**:
Migrations are version control for your database. They let you safely change your database schema without losing data.

**Migration Workflow**:

```bash
# Step 1: Change your model
# models.py: Add new field
# class License(models.Model):
#     new_field = models.CharField(max_length=100, default='')

# Step 2: Create migration
python manage.py makemigrations
# Creates: migrations/0005_license_new_field.py

# Step 3: Review the migration
# Make sure it's safe (doesn't drop data)

# Step 4: Apply migration
python manage.py migrate
# Updates database schema

# Step 5: Deploy
# Commit and deploy to production
```

**Safe Migration Patterns for Large Tables**:

```python
# WRONG: Can lock table for hours with millions of rows
class Migration(migrations.Migration):
    operations = [
        migrations.AddField(
            model_name='document',
            name='status',
            field=models.CharField(max_length=50),  # NULL violates constraint!
        ),
    ]

# RIGHT: Add field as nullable, then set default, then make required
class Migration(migrations.Migration):
    operations = [
        # Step 1: Add field as nullable
        migrations.AddField(
            model_name='document',
            name='status',
            field=models.CharField(max_length=50, null=True),
        ),
        # Step 2: Backfill data (can take time, doesn't lock)
        migrations.RunPython(backfill_status),
        # Step 3: Make not null
        migrations.AlterField(
            model_name='document',
            name='status',
            field=models.CharField(max_length=50),
        ),
    ]

def backfill_status(apps, schema_editor):
    Document = apps.get_model('app', 'Document')
    for doc in Document.objects.all():
        doc.status = 'pending'
        doc.save()
```

---

## 4. CONNECTION TO GENAI SYSTEMS

### Django ORM for Storing AI Results

**Your News App** (GenAI intelligent platform):

```python
from django.db import models
from django.contrib.postgres.fields import ArrayField

class Article(models.Model):
    title = models.CharField(max_length=500)
    content = models.TextField()
    source_url = models.URLField()
    published_date = models.DateTimeField()
    created_at = models.DateTimeField(auto_now_add=True)

class ArticleAnalysis(models.Model):
    # Connected to GenAI systems
    article = models.OneToOneField(Article, on_delete=models.CASCADE)
    
    # From LLM extraction (mentioned in genai_systems_guide.md)
    summary = models.TextField()
    entities = models.JSONField()  # {"persons": [...], "organizations": [...]}
    sentiment = models.CharField(max_length=20)  # positive, negative, neutral
    topics = models.JSONField()  # ["tech", "finance", ...]
    
    # Embeddings for semantic search (RAG system)
    embeddings = models.JSONField()
    # {
    #   "title_embedding": [0.1, 0.2, ...],  # 1536 dimensions for OpenAI
    #   "content_chunks": {
    #     "chunk_0": [0.1, 0.2, ...],
    #     "chunk_1": [0.15, 0.25, ...]
    #   }
    # }
    
    # For RAG retrieval
    content_chunks = models.JSONField()
    # [
    #   {"chunk": "First 500 chars...", "index": 0},
    #   {"chunk": "Next 500 chars...", "index": 1}
    # ]
    
    processed_date = models.DateTimeField(auto_now_add=True)

# For vector similarity search (mentioned in genai_systems_guide.md)
class SemanticSearch(models.Model):
    user_query = models.TextField()
    query_embedding = models.JSONField()  # [0.1, 0.2, ...]
    
    # Store top-k search results
    top_results = models.JSONField()
    # [
    #   {"article_id": 1, "similarity_score": 0.92},
    #   {"article_id": 5, "similarity_score": 0.87}
    # ]
    
    used_for_rag = models.BooleanField(default=False)
    created_at = models.DateTimeField(auto_now_add=True)
```

**How This Connects to GenAI Guide**:

From `genai_systems_guide.md`:
- Embeddings: Store in JSONField
- RAG: Content chunks stored for retrieval
- LLM Results: Summary, entities, sentiment stored
- Similarity Search: Query embedding + top results

---

### Database Design for LLM Results at Scale

**Problem for PwC**: Process millions of documents, extract AI results

```python
# For processing 1M documents (mentioned in system design)
class DocumentBatch(models.Model):
    batch_id = models.CharField(max_length=100, unique=True)
    total_documents = models.BigIntegerField()
    processed_count = models.BigIntegerField(default=0)
    failed_count = models.BigIntegerField(default=0)
    
    status = models.CharField(
        max_length=20,
        choices=[
            ('pending', 'Pending'),
            ('processing', 'Processing'),
            ('completed', 'Completed'),
            ('failed', 'Failed')
        ]
    )
    
    started_at = models.DateTimeField(null=True)
    completed_at = models.DateTimeField(null=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['status', 'created_at']),  # Monitor progress
        ]

class DocumentProcessingResult(models.Model):
    batch = models.ForeignKey(DocumentBatch, on_delete=models.CASCADE)
    document_id = models.CharField(max_length=100)
    
    # AI processing results
    extraction_success = models.BooleanField()
    extracted_data = models.JSONField()
    error_message = models.TextField(null=True)
    
    # Embeddings for vector search
    embedding = models.JSONField()  # [0.1, 0.2, ...]
    
    # For RAG retrieval
    chunks_stored = models.IntegerField()
    retrieval_ready = models.BooleanField(default=False)
    
    processed_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        # CRITICAL for performance at 1M scale
        indexes = [
            models.Index(fields=['batch', 'extraction_success']),
            models.Index(fields=['retrieval_ready']),
            models.Index(fields=['processed_at']),
        ]

# Query efficiently at scale
successful_results = (DocumentProcessingResult.objects
    .filter(batch=batch_obj)
    .filter(extraction_success=True)
    .filter(retrieval_ready=False)
    .values('id', 'extracted_data')
    [:1000])  # Process in batches
```

---

## 5. REAL PROJECT EXAMPLES FROM YOUR WORK

### Project 1: Driving License Verification (Django REST API)

**Architecture**:
```
User Upload
    ↓
FastAPI upload endpoint (async file handling)
    ↓
Celery worker processes document (OCR, validation)
    ↓
Django ORM stores DrivingLicense model
    ↓
Django Admin panel for inspection
    ↓
REST API endpoints (list, retrieve, approve, reject)
```

**Django Models**:
```python
class DrivingLicense(models.Model):
    # References
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    uploaded_by = models.ForeignKey(User, on_delete=models.SET_NULL, 
                                    null=True, related_name='licenses_uploaded')
    
    # License data
    license_number = models.CharField(max_length=50, unique=True, db_index=True)
    document_image = models.ImageField(upload_to='licenses/%Y/%m/')
    
    # AI extraction results
    ocr_extracted = models.JSONField(default=dict)
    # {"name": "...", "number": "...", "expiry": "..."}
    
    extraction_confidence = models.FloatField(null=True)
    
    # Validation
    validation_status = models.CharField(
        max_length=20,
        choices=[
            ('pending', 'Pending'),
            ('verified', 'Verified'),
            ('rejected', 'Rejected'),
        ],
        default='pending',
        db_index=True  # IMPORTANT: Filter by status frequently
    )
    
    # Audit trail
    created_at = models.DateTimeField(auto_now_add=True)
    updated_at = models.DateTimeField(auto_now=True)
    verified_by = models.ForeignKey(User, on_delete=models.SET_NULL, 
                                    null=True, related_name='verified_licenses')
    verified_at = models.DateTimeField(null=True)
    
    # Reason for rejection (if applicable)
    rejection_reason = models.TextField(blank=True)
    
    class Meta:
        ordering = ['-created_at']
        indexes = [
            models.Index(fields=['user', 'validation_status']),  # User's licenses
            models.Index(fields=['validation_status', 'created_at']),  # Admin view
            models.Index(fields=['license_number']),  # Lookup
        ]

class LicenseValidationLog(models.Model):
    # Audit trail (important for compliance!)
    license = models.ForeignKey(DrivingLicense, on_delete=models.CASCADE)
    action = models.CharField(max_length=50)  # "viewed", "approved", "rejected"
    performed_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    reason = models.TextField(blank=True)
    timestamp = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['license', 'timestamp']),
        ]
```

**Django REST Framework Serializers**:
```python
from rest_framework import serializers

class DrivingLicenseSerializer(serializers.ModelSerializer):
    # Include related data
    user_name = serializers.CharField(source='user.get_full_name', read_only=True)
    verified_by_name = serializers.CharField(source='verified_by.get_full_name', read_only=True)
    
    class Meta:
        model = DrivingLicense
        fields = [
            'id', 'license_number', 'user_name',
            'validation_status', 'created_at',
            'ocr_extracted', 'extraction_confidence',
            'verified_at', 'verified_by_name',
            'rejection_reason'
        ]
        read_only_fields = ['id', 'created_at', 'updated_at']

class DrivingLicenseAdminSerializer(serializers.ModelSerializer):
    # More detail for admin
    class Meta:
        model = DrivingLicense
        fields = '__all__'
        read_only_fields = ['created_at', 'updated_at']
```

**Views**:
```python
from rest_framework.decorators import action
from rest_framework.response import Response
from rest_framework.permissions import IsAuthenticated, IsAdminUser

class DrivingLicenseViewSet(viewsets.ModelViewSet):
    serializer_class = DrivingLicenseSerializer
    permission_classes = [IsAuthenticated]
    
    def get_queryset(self):
        # Optimization: Use select_related for user
        if self.request.user.is_staff:
            return DrivingLicense.objects.select_related('user', 'verified_by')
        return DrivingLicense.objects.filter(user=self.request.user)
    
    def get_serializer_class(self):
        # Different serializer for admin
        if self.request.user.is_staff:
            return DrivingLicenseAdminSerializer
        return DrivingLicenseSerializer
    
    @action(detail=True, methods=['post'], permission_classes=[IsAdminUser])
    def approve(self, request, pk=None):
        license = self.get_object()
        license.validation_status = 'verified'
        license.verified_by = request.user
        license.verified_at = timezone.now()
        license.save()
        
        # Log action
        LicenseValidationLog.objects.create(
            license=license,
            action='approved',
            performed_by=request.user,
            reason=request.data.get('reason', '')
        )
        
        return Response({'status': 'approved'})
```

---

### Project 2: News App (AI-Assisted Intelligence with GenAI)

**How Django + GenAI works together**:

```python
# Store articles
class Article(models.Model):
    title = models.CharField(max_length=500, db_index=True)
    content = models.TextField()
    source_url = models.URLField()
    published_date = models.DateTimeField(db_index=True)
    fetched_at = models.DateTimeField(auto_now_add=True)

# Store AI analysis results (from genai_systems_guide.md)
class ArticleAI(models.Model):
    article = models.OneToOneField(Article, on_delete=models.CASCADE)
    
    # LLM extraction results
    summary = models.TextField()
    key_points = models.JSONField()
    
    # Embeddings (for RAG semantic search)
    embeddings_model = models.CharField(max_length=50)  # "text-embedding-3-small"
    content_embeddings = models.JSONField()  # Store vector
    
    # For vector database (ChromaDB mentioned in genai_systems_guide.md)
    vector_db_id = models.CharField(max_length=100, unique=True)
    
    processed_at = models.DateTimeField(auto_now_add=True)

# User searches
class UserSearch(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    query = models.TextField()
    
    # Store the embedding of user's query
    query_embedding = models.JSONField()
    
    # Top results found (RAG retrieval)
    top_results = models.JSONField()
    # [
    #   {"article_id": 1, "similarity": 0.92},
    #   {"article_id": 5, "similarity": 0.87}
    # ]
    
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['user', 'created_at']),  # User's search history
        ]
```

---

## 6. INTERVIEW QUESTIONS & ANSWERS

### Question 1: Explain Your Database Design Choices

**Category**: Technical  
**Difficulty**: Medium  
**Time Expected**: 5 minutes

**Simple Answer**:
"In the Driving License project, I used Django with PostgreSQL. Django's ORM handled relationships between users and licenses. I added indexes on fields we queried frequently (user, status, license number) to keep queries fast."

**Professional Answer**:
"I chose Django with a relational database for the License Verification project because:

1. **Schema Clarity**: Models define the database schema upfront. Django migrations handle schema evolution safely.

2. **Relationships**: Foreign keys automatically handle the one-to-many relationship between users and licenses. Django's ORM makes these queries convenient.

3. **Optimization**: I used select_related() to avoid N+1 queries, and added indexes on frequently queried fields (user_id, validation_status, license_number).

4. **Audit Trail**: The model structure naturally supports creating an audit log - storing who validated what and when.

5. **Admin Interface**: Django's auto-generated admin panel was invaluable for inspectors to review submissions.

For scaling to millions of records, I'd also consider:
- Database replication (read replicas for expensive queries)
- Partitioning large tables by date
- Archiving old records to separate tables
- Using NoSQL for high-volume AI results (JSONField works well)"

**Natural Conversational Answer**:
"So for the license project, I went with Django and PostgreSQL. The reason is pretty straightforward - Django's ORM makes relationships between users and licenses really clean. You define the models in Python and Django handles the SQL.

The big thing with a project like that is performance. When you're dealing with thousands of licenses, you need to be careful about how you query. I used select_related() to fetch the user information along with the license in one query instead of separate queries for each license.

And then there's the admin panel. Django gives you that for free - just add your models and you get a whole admin interface that inspectors can use to review submissions. That's huge for a real project."

**Follow-up Questions to Expect**:
1. "How would you handle this at 10 million licenses?"
2. "What database would you choose for the AI extraction results?"
3. "How do you handle schema migrations without downtime?"

---

### Question 2: What's the Difference Between select_related() and prefetch_related()?

**Category**: Technical  
**Difficulty**: Medium  
**Time Expected**: 3 minutes

**Simple Answer**:
"select_related() is for one-to-one and foreign key relationships. It uses a SQL JOIN to get everything in one query. prefetch_related() is for many-to-many and reverse foreign keys. It fetches the related objects separately but loads them into memory."

**Professional Answer**:
"These are query optimization techniques:

**select_related() - For one-to-one and ForeignKey**:
```python
# Without: 2 queries
licenses = License.objects.all()[:100]
for l in licenses:
    print(l.user.name)  # 100 extra queries!

# With: 1 query (SQL JOIN)
licenses = License.objects.select_related('user').all()[:100]
for l in licenses:
    print(l.user.name)  # No extra queries
```

Generates:
```sql
SELECT license.*, user.* FROM license
JOIN user ON license.user_id = user.id
LIMIT 100;
```

**prefetch_related() - For Many-to-Many and reverse ForeignKey**:
```python
# Without: N+1 problem
audits = Audit.objects.all()
for a in audits:
    regulations = a.regulations.all()  # Query for each!

# With: 2 queries (load audits, then load all regulations)
audits = Audit.objects.prefetch_related('regulations').all()
for a in audits:
    regulations = a.regulations.all()  # Already in memory
```

Generates:
```sql
SELECT * FROM audit;
SELECT * FROM audit_regulations WHERE audit_id IN (1,2,3,...);
```

**When to Use**:
- select_related(): One-to-one, ForeignKey (use JOIN)
- prefetch_related(): Many-to-many, reverse ForeignKey (fetch separately)

**Impact**: Difference between 1ms and 10s response time at scale."

**Follow-up Questions**:
1. "When would you use only() or defer()?"
2. "How do you debug N+1 query issues?"

---

### Question 3: How Would You Design a Database for PwC's Audit System?

**Category**: System Design  
**Difficulty**: Hard  
**Time Expected**: 10 minutes

**Simple Answer**:
"For an audit system processing millions of documents, I'd need tables for: companies being audited, documents, extracted data from AI analysis, audit results, and compliance findings. I'd use proper indexing on frequently queried fields and consider data partitioning by date or company."

**Professional Answer** (see System Design section below)

---

## 7. SYSTEM DESIGN: PwC AUDIT DATABASE

### Problem Statement
Design a database and API for PwC's audit system that:
- Processes 1 million documents per year
- Supports multiple auditors accessing concurrently
- Maintains audit trail for compliance
- Stores AI-extracted structured data
- Enables semantic search over documents (RAG)

### Schema Design

```python
# Companies being audited
class Client(models.Model):
    name = models.CharField(max_length=500)
    industry = models.CharField(max_length=100)
    country = models.CharField(max_length=50)
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['country', 'industry']),
        ]

# Audits (time-limited engagements)
class Audit(models.Model):
    STATUS_CHOICES = [
        ('planning', 'Planning'),
        ('in_progress', 'In Progress'),
        ('completed', 'Completed'),
    ]
    
    client = models.ForeignKey(Client, on_delete=models.CASCADE)
    audit_type = models.CharField(max_length=50)  # financial, compliance, operational
    status = models.CharField(max_length=20, choices=STATUS_CHOICES)
    
    start_date = models.DateField()
    end_date = models.DateField(null=True)
    
    lead_auditor = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    team_members = models.ManyToManyField(User, related_name='audit_team')
    
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['client', 'status']),
            models.Index(fields=['start_date', 'status']),
        ]

# Financial documents
class FinancialDocument(models.Model):
    audit = models.ForeignKey(Audit, on_delete=models.CASCADE)
    document_type = models.CharField(max_length=50)  # income_statement, balance_sheet
    
    document_file = models.FileField(upload_to='audits/%Y/%m/')
    uploaded_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    uploaded_at = models.DateTimeField(auto_now_add=True)
    
    # Processing status
    processing_status = models.CharField(
        max_length=20,
        choices=[
            ('pending', 'Pending'),
            ('processing', 'Processing'),
            ('completed', 'Completed'),
            ('failed', 'Failed'),
        ]
    )
    
    class Meta:
        indexes = [
            models.Index(fields=['audit', 'processing_status']),
            models.Index(fields=['document_type', 'uploaded_at']),
        ]

# AI extraction results (from genai_systems_guide.md)
class DocumentAnalysis(models.Model):
    document = models.OneToOneField(FinancialDocument, on_delete=models.CASCADE)
    
    # Extracted data (AI processed)
    extracted_data = models.JSONField()
    # {
    #   "revenue": 1000000,
    #   "expenses": 600000,
    #   "net_income": 400000,
    #   "entities": ["Company X", "John Smith"],
    #   "anomalies": ["unusual_transaction_1"]
    # }
    
    # Confidence scores
    confidence_score = models.FloatField()
    
    # For RAG semantic search
    content_chunks = models.JSONField()  # Break document into chunks
    embeddings = models.JSONField()       # Vector embeddings
    
    # Processing metadata
    processed_at = models.DateTimeField(auto_now_add=True)
    ai_model = models.CharField(max_length=100)  # e.g., "gpt-4", "claude-3"
    processing_time_ms = models.IntegerField()
    
    class Meta:
        indexes = [
            models.Index(fields=['confidence_score']),  # Find low confidence
        ]

# Audit findings
class AuditFinding(models.Model):
    SEVERITY_CHOICES = [
        ('low', 'Low'),
        ('medium', 'Medium'),
        ('high', 'High'),
        ('critical', 'Critical'),
    ]
    
    audit = models.ForeignKey(Audit, on_delete=models.CASCADE)
    document = models.ForeignKey(FinancialDocument, on_delete=models.CASCADE)
    
    description = models.TextField()
    severity = models.CharField(max_length=20, choices=SEVERITY_CHOICES)
    
    # AI or human identified
    identified_by = models.CharField(
        max_length=10,
        choices=[('ai', 'AI'), ('human', 'Human')]
    )
    identified_by_user = models.ForeignKey(User, on_delete=models.SET_NULL, 
                                          null=True, related_name='findings')
    
    # Resolution
    status = models.CharField(max_length=20, default='open')  # open, investigating, resolved
    resolution = models.TextField(blank=True)
    resolved_by = models.ForeignKey(User, on_delete=models.SET_NULL, 
                                   null=True, related_name='resolved_findings')
    resolved_at = models.DateTimeField(null=True)
    
    created_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['audit', 'severity', 'status']),
            models.Index(fields=['identified_by', 'severity']),
        ]

# Compliance check results
class ComplianceCheck(models.Model):
    audit = models.ForeignKey(Audit, on_delete=models.CASCADE)
    regulation_code = models.CharField(max_length=50)  # e.g., "SOX", "GDPR"
    
    check_status = models.CharField(
        max_length=20,
        choices=[
            ('compliant', 'Compliant'),
            ('non_compliant', 'Non-Compliant'),
            ('needs_review', 'Needs Review'),
        ]
    )
    
    evidence_documents = models.ManyToManyField(FinancialDocument)
    notes = models.TextField()
    
    checked_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    checked_at = models.DateTimeField(auto_now_add=True)
    
    class Meta:
        indexes = [
            models.Index(fields=['audit', 'check_status']),
            models.Index(fields=['regulation_code', 'check_status']),
        ]

# Audit trail (who did what, when)
class AuditLog(models.Model):
    audit = models.ForeignKey(Audit, on_delete=models.CASCADE)
    
    action = models.CharField(max_length=100)  # created, approved, rejected, resolved
    description = models.TextField()
    
    performed_by = models.ForeignKey(User, on_delete=models.SET_NULL, null=True)
    performed_at = models.DateTimeField(auto_now_add=True)
    
    # For compliance: what changed
    changed_fields = models.JSONField(default=dict)
    # {"status": {"from": "pending", "to": "approved"}}
    
    class Meta:
        indexes = [
            models.Index(fields=['audit', 'performed_at']),  # Audit history
            models.Index(fields=['performed_by', 'performed_at']),  # User activity
        ]
```

### Key Design Decisions

**1. Normalization**:
- Separate tables for clients, audits, documents, findings
- No repeating groups or redundant data
- Clean relationships with foreign keys

**2. Indexing Strategy**:
- Index on frequently queried combinations: (audit, status), (client, status)
- Index on timestamp fields for time-range queries
- Index on severity for finding priority

**3. Audit Trail**:
- Every action logged in AuditLog
- Who made changes, when, what changed
- Critical for compliance regulations (SOX, GDPR)

**4. AI Integration**:
- DocumentAnalysis stores extracted data and embeddings
- For RAG (mentioned in genai_systems_guide.md)
- Confidence scores for quality control

**5. Scalability**:
- For 1M documents/year = ~2,700 documents/day
- Each document can generate multiple findings
- Indexes keep queries fast even with large tables
- Can partition tables by audit date if needed

### Query Patterns

```python
# Dashboard: Recent findings by severity
findings = (AuditFinding.objects
    .filter(audit__status='in_progress')
    .select_related('audit', 'document', 'identified_by_user')
    .order_by('-severity', '-created_at')
    [:100])

# Auditor's worklist
auditor_findings = (AuditFinding.objects
    .filter(identified_by_user=auditor, status='open')
    .select_related('audit', 'document')
    .prefetch_related('document__documentanalysis'))

# Compliance status
compliance_status = (ComplianceCheck.objects
    .filter(audit=audit)
    .values('regulation_code')
    .annotate(
        total=Count('id'),
        compliant=Count('id', filter=Q(check_status='compliant')),
        non_compliant=Count('id', filter=Q(check_status='non_compliant'))
    ))

# AI accuracy analysis
ai_vs_human = (AuditFinding.objects
    .filter(audit__end_date__gte='2026-01-01')
    .values('identified_by')
    .annotate(
        count=Count('id'),
        high_severity=Count('id', filter=Q(severity='critical')),
        resolution_rate=Count('id', filter=Q(status='resolved')) / Count('id') * 100
    ))
```

---

## CONNECTING TO OTHER DOCUMENTS

### To Python Internals Deep Dive
- **GIL Impact**: Database queries release the GIL, so asyncio/threading works well with Django
- **Memory Management**: Large querysets can consume memory; use `.iterator()` or `.values()`

### To FastAPI Guide
- **When to Use**: Django for monolithic with database; FastAPI for microservices without heavy DB
- **Async Views**: Django 4.1+ supports async views, similar to FastAPI

### To GenAI Systems Guide
- **Storing Embeddings**: Use JSONField to store vector embeddings
- **RAG System**: Store document chunks + embeddings for semantic search
- **LLM Results**: Extract data via LLM, store in JSONField with confidence scores

### To System Design
- **Database Design**: Chapter 3 covers enterprise database patterns
- **Scaling**: Use indexes, query optimization, and partitioning for large tables
- **Audit Trail**: AuditLog pattern supports compliance requirements

---

## SUMMARY

**For Your PwC Interview**:

1. **Know Django well**: Explain ORM, models, migrations, admin
2. **Understand relationships**: ForeignKey, ManyToMany, and optimization
3. **Performance matters**: select_related(), prefetch_related(), indexing
4. **Scale thinking**: How to handle millions of records, partitioning, archiving
5. **GenAI integration**: Storing AI results, embeddings, RAG patterns
6. **Compliance**: Audit trail, versioning, data integrity

**Real Projects**: Reference your Driving License and News App projects with specific database design choices.

**PwC Consulting**: Think about audit trails, compliance, regulatory requirements - these drive database design decisions.

---

**Next Steps**:
1. Review MOCK_INTERVIEW_QUESTIONS.md for database-related questions
2. Practice designing a database schema for an enterprise problem
3. Reference this guide when building your practice projects
