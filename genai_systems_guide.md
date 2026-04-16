# GenAI Systems: Complete Guide for Interviews
**From LLMs to RAG to Production Systems**

---

## 1. LARGE LANGUAGE MODELS (LLMs) - THE FOUNDATION
**بڑے زبان ماڈلز - بنیاد**

### What an LLM Is

**Simple Explanation**:
- An LLM is a giant mathematical model (بہت بڑا ریاضیاتی نمونہ) trained on text from the internet
- It predicts the next word (اگلا لفظ سمجھتا ہے) given previous words (پچھلے الفاظ سے)
- With billions of parameters (اربوں تبدیلیوں والا)، it becomes surprisingly intelligent (حیرت انگیز طور پر ذہین)
- Examples: GPT-4, Claude 3, Llama 2

---

### How LLMs Work (Honest Version)

**Training Phase** (done by companies, not you):
```
Training Data
    ↓
"The capital of France is Paris"
"France is a country in Europe"
"Paris is the largest city in France"
    ↓
Model learns patterns:
- After "France" → likely "is", "has", "with"
- After "capital" → likely "of", "city"
- After "Paris" → likely "is", "has", "city"
    ↓
Billions of parameters tuned (weights adjusted)
    ↓
Result: A model that predicts reasonable next words
```

**Inference Phase** (what you use in production):
```
You: "What is the capital of France?"
    ↓
Model tokenizes: ["What", "is", "the", "capital", "of", "France", "?"]
    ↓
For each position, predicts next token probability:
- Position 0 ("What"): Next word likely "is" (95%)
- Position 1 ("is"): Next word likely "the" (98%)
- Position 2 ("the"): Next word likely "capital" (92%)
- ...
- Position 6 ("France"): Next word likely "Paris" (87%)
    ↓
Selects highest probability words
    ↓
Output: "Paris is the capital of France"
```

---

### Interview Question: "How do LLMs work?"

**Simple Answer**:
"LLMs are neural networks trained on massive amounts of text to predict the next word given previous words. With billions of parameters, they learn language patterns and can generate coherent text and answer questions."

**Professional Answer**:
"Large Language Models are transformer-based neural networks trained using next-token prediction on massive text corpora:

**Architecture**:
- **Transformer Stack**: Multiple layers of self-attention mechanisms
- **Tokenization**: Text broken into tokens (word pieces)
- **Embeddings**: Each token converted to high-dimensional vector
- **Self-Attention**: Each token attends to all previous tokens
- **Feed-Forward**: Non-linear transformation of each token
- **Output Layer**: Predicts probability of next token

**Training**:
- Objective: Minimize loss between predicted and actual next tokens
- Scale: Trained on trillions of tokens from internet
- Parameters: GPT-4 has 1.7+ trillion parameters

**Inference (Your Use)**:
1. Input: User prompt
2. Tokenize input
3. Pass through model
4. Get probability distribution for next token
5. Sample/select best token
6. Repeat until stop token or max length
7. Detokenize into text output

**Key Limitations**:
- No real-world knowledge (training cutoff)
- Hallucinations: Confident but false statements
- No access to current data
- No interaction with external systems
- Context limited (token window)

**Solution**: RAG (Retrieval Augmented Generation)"

---

## 2. EMBEDDINGS & VECTOR SPACE
**سمندھ اور سمتیہ کی جگہ**

### What Embeddings Are

**Simple Explanation**:
- An embedding is a way to represent text as numbers (الفاظ کو نمبروں میں تبدیل کرنا) - a vector (سمتیہ)
- Similar text gets similar embeddings (ملتے جلتے الفاظ کو ملتے الفاظ ملتے ہیں)
- Allows you to do math on text: compare (موازنہ)، search (تلاش)، cluster (گروہ بندی)

**Analogy**:
Think of a map where similar words are placed close together (ایک نقشہ جہاں ملتے الفاظ قریب ہیں):
- "king" and "queen" are close
- "dog" and "cat" are close
- "dog" and "car" are far apart

---

### How Embeddings Work

```python
from openai import OpenAI

client = OpenAI()

# Get embedding for text
response = client.embeddings.create(
    model="text-embedding-3-small",
    input="The quick brown fox jumps over the lazy dog"
)

embedding = response.data[0].embedding
# Output: [-0.00380706, 0.0042346, -0.0034562, ..., 0.00891203]
# 1536-dimensional vector!

print(len(embedding))  # 1536 dimensions
```

**What Embeddings Look Like**:
```
"Paris is the capital of France"
    ↓
[0.142, -0.567, 0.234, -0.891, ..., 0.456]  # 1536 numbers
    
"The capital of France is Paris"
    ↓
[0.145, -0.564, 0.237, -0.889, ..., 0.458]  # Very similar!

"Pizza is delicious"
    ↓
[-0.823, 0.234, 0.567, 0.123, ..., -0.234]  # Very different!
```

---

### Similarity Search

```python
import numpy as np

def cosine_similarity(a, b):
    """Measure similarity between two vectors (0 to 1)"""
    return np.dot(a, b) / (np.linalg.norm(a) * np.linalg.norm(b))

# Get embeddings
text1_embed = get_embedding("Paris is the capital of France")
text2_embed = get_embedding("The capital of France is Paris")
text3_embed = get_embedding("I like pizza")

# Calculate similarities
sim_1_2 = cosine_similarity(text1_embed, text2_embed)  # ~0.98 (very similar)
sim_1_3 = cosine_similarity(text1_embed, text3_embed)  # ~0.12 (different)

print(f"Text 1 & 2: {sim_1_2:.2f}")  # 0.98
print(f"Text 1 & 3: {sim_1_3:.2f}")  # 0.12
```

---

### Interview Question: "What are embeddings and why are they important?"

**Simple Answer**:
"Embeddings convert text into numerical vectors that capture meaning. Similar text gets similar vectors, allowing you to measure similarity, search, and cluster text efficiently."

**Professional Answer**:
"Embeddings are dense vector representations of text learned by neural networks. They capture semantic meaning in a way that allows mathematical operations:

**How They Work**:
- Each word/phrase → high-dimensional vector (e.g., 1536 dimensions)
- Training: Model learns to place similar concepts near each other
- Result: Can measure similarity using cosine distance

**Key Properties**:
- Semantic similarity preserved in vector space
- Cosine distance measures relevance (0-1 scale)
- Enables fast similarity search (HNSW indices)
- Enables clustering of similar documents

**Use Cases**:
1. **Semantic Search**: Find documents similar to query
2. **Clustering**: Group similar documents
3. **Recommendation**: Suggest related content
4. **Duplicate Detection**: Find similar documents
5. **Classification**: Classify based on embedding similarity

**In Practice**:
```python
# Index documents once
documents = ["Paris is in France", "Tokyo is in Japan", "Pizza recipe"]
embeddings = [get_embedding(doc) for doc in documents]

# Index in vector DB
vector_db.add(embeddings, ids=range(len(embeddings)))

# Query
query = "What is the capital of France?"
query_embedding = get_embedding(query)

# Find most similar
results = vector_db.search(query_embedding, k=3)
# Returns: ["Paris is in France"] (cosine sim: 0.87)
```

**Vector Database Examples**:
- ChromaDB (lightweight)
- Pinecone (cloud)
- Qdrant (open source)
- Weaviate (enterprise)
- FAISS (Facebook, CPU/GPU)"

---

## 3. RAG: RETRIEVAL AUGMENTED GENERATION
**حاصل کے ساتھ تیار کرنا**

### The Problem RAG Solves

**Problem**: LLMs have training cutoff (تربیت کی حد) and hallucinate (جھوٹ بولتے ہیں)
```
User: "What was announced at PwC's latest AI summit?"
LLM: *Makes up answer* "PwC announced..."
Reality: We don't know - knowledge cutoff was 2024
```

**Solution**: RAG - Augment (بہتر بنانا) LLM with real data (حقیقی معلومات سے)
```
User: "What was announced at PwC's latest AI summit?"
    ↓
System: Search documents for "PwC AI summit"
    ↓
Found: [Document A, Document B, Document C]
    ↓
Prompt: "Based on these documents, answer: What was announced..."
    ↓
LLM: Uses documents as context
    ↓
Response: "According to the documents, PwC announced..."
```

---

### RAG Architecture

```
┌─────────────────────────────────────────────────────┐
│                  User Interface                     │
│                  (Chat, Web, etc.)                  │
└──────────────────────┬──────────────────────────────┘
                       ↓
┌─────────────────────────────────────────────────────┐
│                  FastAPI Backend                    │
│         (Route queries, manage conversation)        │
└──────────────────────┬──────────────────────────────┘
                       ↓
        ┌──────────────┴──────────────┐
        ↓                             ↓
   ┌─────────────┐          ┌──────────────────┐
   │   Retrieve  │          │   LangChain      │
   │   Phase     │          │   Orchestration  │
   └─────────────┘          └──────────────────┘
        ↓                             ↓
   ┌─────────────────────────────────────────┐
   │   Query Embedding (OpenAI API)          │
   │   (Convert user query to vector)        │
   └──────────────┬──────────────────────────┘
                  ↓
   ┌──────────────────────────────────────────┐
   │   Vector Database (ChromaDB)             │
   │   (Search for similar documents)         │
   │   Returns: Top K most relevant documents │
   └──────────────┬──────────────────────────┘
                  ↓
   ┌──────────────────────────────────────┐
   │   Build Prompt with Context          │
   │   "Based on these documents: [...]   │
   │    Answer this question: [...]"      │
   └──────────────┬───────────────────────┘
                  ↓
   ┌──────────────────────────────────────┐
   │   LLM (OpenAI GPT-4)                 │
   │   Generates response using context   │
   └──────────────┬───────────────────────┘
                  ↓
   ┌──────────────────────────────────────┐
   │   Response to User                   │
   │   (With source attribution)          │
   └──────────────────────────────────────┘
```

---

### RAG Implementation Example

```python
from fastapi import FastAPI
from langchain.chat_models import ChatOpenAI
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import Chroma
from langchain.prompts import ChatPromptTemplate
from langchain.schema.runnable import RunnablePassthrough

app = FastAPI()

# Initialize components
embeddings = OpenAIEmbeddings()
vector_store = Chroma(embedding_function=embeddings)
llm = ChatOpenAI(model="gpt-4")

# Load documents into vector DB
documents = load_documents("pdfs/")  # Load all PDFs
for doc in documents:
    vector_store.add_texts([doc.text], metadatas=[{"source": doc.source}])

# Define RAG chain
retriever = vector_store.as_retriever(search_kwargs={"k": 5})

prompt_template = ChatPromptTemplate.from_template("""
You are a helpful assistant answering questions about our documents.

Context documents:
{context}

Question: {question}

Answer based only on the provided documents. If the answer is not in the documents, say so.
""")

rag_chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | prompt_template
    | llm
)

@app.post("/chat")
async def chat(message: str):
    """Chat with RAG system"""
    
    # Retrieve relevant documents
    relevant_docs = retriever.get_relevant_documents(message)
    
    # Generate response
    response = rag_chain.invoke(message)
    
    # Add source attribution
    sources = [doc.metadata["source"] for doc in relevant_docs]
    
    return {
        "answer": response.content,
        "sources": sources
    }

# Usage:
# POST /chat
# {"message": "What was announced at PwC's latest summit?"}
# Returns:
# {
#   "answer": "According to the documents, PwC announced...",
#   "sources": ["pwc_ai_summit_2024.pdf", "press_release.pdf"]
# }
```

---

### Interview Question: "What is RAG and how does it differ from fine-tuning?"

**Simple Answer**:
"RAG (Retrieval Augmented Generation) retrieves relevant documents and gives them to the LLM as context. Fine-tuning trains the model on new data. RAG is faster and cheaper; fine-tuning is more accurate for specific tasks."

**Professional Answer**:
"RAG and fine-tuning are two different approaches to make LLMs useful with your data:

**RAG (Retrieval Augmented Generation)**:
- Retrieve relevant documents from a database
- Include them in the prompt as context
- Let the LLM answer based on context
- Cost: ~$0.001 per query (API calls)
- Speed: Real-time
- Maintenance: Update documents anytime
- Knowledge: Always current

Process:
1. User query → embedding
2. Vector search → retrieve 5 relevant docs
3. Build prompt: "Context: [...] Question: [...]"
4. Call LLM → get answer

**Fine-Tuning**:
- Train LLM on your specific data
- Update model weights
- Cost: $100-10,000+ upfront training cost
- Speed: Faster inference
- Maintenance: Need to retrain for new data
- Knowledge: Fixed at training time

Process:
1. Prepare training data
2. Fine-tune model: 1-24 hours
3. Deploy fine-tuned model
4. Use as normal LLM

**When to Use What**:

RAG ✓ when:
- Knowledge changes frequently
- Need current information
- Cost-conscious
- Quick implementation needed
- Knowledge base is large

Fine-Tuning ✓ when:
- Want specific writing style
- Need specialized reasoning
- Have labeled data
- Performance critical
- Knowledge is stable

**In Practice at PwC**:
RAG for:
- Compliance Q&A (regulations change)
- Document analysis (new deals daily)
- Knowledge search (case studies)

Fine-Tuning for:
- Specialized audit reports
- Custom risk assessment models
- Company-specific compliance checking

**Hybrid Approach**:
1. Use RAG for retrieval (current documents)
2. Use fine-tuned model for reasoning
3. Combine results"

---

## 4. LANGCHAIN: THE GLUE

### What LangChain Is

**Simple Explanation**:
- LangChain is a framework that makes it easy to build LLM applications
- It handles chains, prompts, memory, and interactions
- You focus on logic, it handles the plumbing

---

### LangChain Core Concepts

```python
from langchain.llms import OpenAI
from langchain.prompts import ChatPromptTemplate
from langchain.schema.runnable import RunnablePassthrough
from langchain.chains import LLMChain

# 1. LLM
llm = ChatOpenAI(model="gpt-4")

# 2. Prompt Template
prompt = ChatPromptTemplate.from_template("""
You are a Python expert.
Explain {concept} in simple terms.
""")

# 3. Chain (LLM + Prompt)
chain = prompt | llm

# 4. Run
response = chain.invoke({"concept": "async/await"})
print(response.content)

# 5. More Complex Chain
from langchain.schema import BaseOutputParser

class JSONParser(BaseOutputParser):
    def parse(self, text: str):
        import json
        return json.loads(text)

json_chain = prompt | llm | JSONParser()
```

---

### LangChain for RAG

```python
from langchain.document_loaders import PDFLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import Chroma
from langchain.chains import RetrievalQA

# 1. Load documents
loader = PDFLoader("document.pdf")
documents = loader.load()

# 2. Split into chunks
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200
)
chunks = splitter.split_documents(documents)

# 3. Create embeddings
embeddings = OpenAIEmbeddings()

# 4. Store in vector database
vector_db = Chroma.from_documents(
    documents=chunks,
    embedding=embeddings
)

# 5. Create RAG chain
qa_chain = RetrievalQA.from_chain_type(
    llm=ChatOpenAI(),
    retriever=vector_db.as_retriever(),
    chain_type="stuff"
)

# 6. Use
answer = qa_chain.run("What is the document about?")
```

---

## 5. PRODUCTION GENAI SYSTEM DESIGN

### Complete Example: Enterprise AI Assistant

```python
# Structure
project/
├── main.py
├── core/
│   ├── config.py      # OpenAI keys, model config
│   └── security.py    # API auth
├── services/
│   ├── llm_service.py        # LLM interactions
│   ├── embedding_service.py  # Embeddings
│   └── rag_service.py        # RAG logic
├── db/
│   ├── session.py
│   └── models.py       # Document models
├── api/
│   └── chat.py         # Chat endpoints
└── workers/
    └── document_indexing.py # Background indexing
```

**main.py - App Setup**:
```python
from fastapi import FastAPI
from contextlib import asynccontextmanager

# Initialize services on startup
@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup
    print("Loading vector database...")
    vector_db = await load_vector_db()
    app.state.vector_db = vector_db
    
    yield
    
    # Shutdown
    print("Cleaning up...")

app = FastAPI(lifespan=lifespan)

@app.post("/chat")
async def chat(message: str, request: Request):
    vector_db = request.app.state.vector_db
    rag_service = RAGService(vector_db)
    
    response = await rag_service.chat(message)
    
    return {
        "message": response["answer"],
        "sources": response["sources"],
        "confidence": response["confidence"]
    }
```

**services/rag_service.py - RAG Logic**:
```python
from langchain.chat_models import ChatOpenAI
from langchain.vectorstores import Chroma
from langchain.prompts import ChatPromptTemplate
from datetime import datetime

class RAGService:
    def __init__(self, vector_db):
        self.vector_db = vector_db
        self.llm = ChatOpenAI(
            model="gpt-4",
            temperature=0.2,  # Less creative, more accurate
            max_tokens=2000
        )
    
    async def chat(self, user_message: str, session_id: str = None):
        # 1. Retrieve documents
        relevant_docs = self.vector_db.similarity_search(
            user_message,
            k=5  # Top 5 documents
        )
        
        # 2. Format context
        context = self._format_context(relevant_docs)
        
        # 3. Build prompt
        prompt = self._build_prompt(user_message, context)
        
        # 4. Get LLM response
        response = self.llm.invoke(prompt)
        
        # 5. Score confidence
        confidence = self._score_confidence(
            user_message,
            response.content,
            relevant_docs
        )
        
        # 6. Log for audit
        await self._log_interaction(
            user_message,
            response.content,
            relevant_docs,
            confidence,
            session_id
        )
        
        return {
            "answer": response.content,
            "sources": [doc.metadata["source"] for doc in relevant_docs],
            "confidence": confidence
        }
    
    def _build_prompt(self, question: str, context: str):
        return ChatPromptTemplate.from_template("""
You are a helpful enterprise assistant.

Based on the following documents, answer the user's question.
If the answer is not in the documents, say so clearly.

Documents:
{context}

Question: {question}

Answer:
""").format(context=context, question=question)
    
    def _format_context(self, docs):
        return "\n\n".join([
            f"Document: {doc.metadata['source']}\n{doc.page_content}"
            for doc in docs
        ])
    
    def _score_confidence(self, question, answer, docs):
        # Confidence based on:
        # 1. Number of relevant documents
        # 2. Relevance scores
        # 3. Answer mentions sources
        confidence = 0.0
        
        confidence += min(len(docs) / 5, 1.0) * 0.3  # Document count
        confidence += 0.7  # LLM confidence (could parse from response)
        
        return min(confidence, 1.0)
    
    async def _log_interaction(self, question, answer, docs, confidence, session_id):
        # Log for audit trail and monitoring
        log_entry = {
            "timestamp": datetime.now(),
            "session_id": session_id,
            "question": question,
            "answer": answer,
            "num_docs": len(docs),
            "confidence": confidence
        }
        # Save to database
```

---

## 6. INTERVIEW QUESTIONS: GENAI SYSTEMS

### Question: "Design an AI system to analyze 1M financial documents for compliance."

**Answer**:
```
Problem:
- 1M documents (PDFs, spreadsheets, images)
- Need to check: "Does this doc comply with regulations X, Y, Z?"
- Process in reasonable time (days, not weeks)
- High accuracy (compliance critical)

Architecture:

┌──────────────────┐
│ Document Storage │
│ (S3)             │
└────────┬─────────┘
         ↓
┌──────────────────────────────────────┐
│ Document Processing Pipeline         │
│ 1. Extract text (OCR for images)     │
│ 2. Split into chunks                 │
│ 3. Create embeddings                 │
│ 4. Index in vector DB                │
│ Run in parallel: Azure Functions     │
│ Queue-based: Azure Service Bus       │
└────────┬─────────────────────────────┘
         ↓
┌──────────────────────────────────────┐
│ Vector Database (Qdrant)             │
│ Stores 1M document embeddings        │
│ Fast similarity search               │
└────────┬─────────────────────────────┘
         ↓
┌──────────────────────────────────────┐
│ Compliance Check Pipeline            │
│ For each regulation:                 │
│ 1. Retrieve relevant docs (RAG)      │
│ 2. Call LLM: "Check compliance"      │
│ 3. Score result (confident?)         │
│ 4. If low confidence, mark review    │
└────────┬─────────────────────────────┘
         ↓
┌──────────────────────────────────────┐
│ Results Database (PostgreSQL)        │
│ Compliance status per document       │
│ Detailed findings                    │
│ Audit trail                          │
└──────────────────────────────────────┘

Timeline:
- Processing: 50k docs/day = 20 days with 10 workers
- LLM calls: 1M docs * 3 regulations = 3M API calls
- Cost: ~$1-3 per 1000 calls = $3-9K total
- Parallelization: Process docs + compliance checks in parallel

Implementation Steps:
1. Phase 1: Process 10k docs, validate accuracy
2. Phase 2: Scale to 100k, optimize embedding/LLM calls
3. Phase 3: Scale to 1M, add monitoring
4. Phase 4: Production rollout with human review loop

Monitoring:
- % compliance findings
- Processing time per document
- LLM cost per document
- False positive rate (manual audits)
```

---

## Summary: GenAI Interview Checklist

Before your interview, understand:

- [ ] LLMs: How they work, limitations, capabilities
- [ ] Embeddings: Vector space, similarity search
- [ ] RAG: When/how to use, vs fine-tuning
- [ ] LangChain: Core abstractions, chains, memory
- [ ] Vector Databases: ChromaDB, Qdrant, Pinecone
- [ ] Production Systems: Scaling, monitoring, cost
- [ ] Prompt Engineering: Few-shot, chain-of-thought
- [ ] API Integration: OpenAI, Claude, Hugging Face
- [ ] Error Handling: Hallucinations, confidence scoring

**Next Section**: System Design Practice Questions
