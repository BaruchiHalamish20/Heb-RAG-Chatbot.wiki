<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Hebrew RAG Chatbot: Comprehensive Technical Architecture</h1>
<h2>Table of Contents</h2>
<ol>
<li><a href="https://claude.ai/chat/fecc1503-d442-46dd-96c8-7f8796a0abbf#1-tech-stack-selection">Tech Stack Selection</a></li>
<li><a href="https://claude.ai/chat/fecc1503-d442-46dd-96c8-7f8796a0abbf#2-data-processing-pipeline">Data Processing Pipeline</a></li>
<li><a href="https://claude.ai/chat/fecc1503-d442-46dd-96c8-7f8796a0abbf#3-system-architecture">System Architecture</a></li>
<li><a href="https://claude.ai/chat/fecc1503-d442-46dd-96c8-7f8796a0abbf#4-implementation-roadmap">Implementation Roadmap</a></li>
<li><a href="https://claude.ai/chat/fecc1503-d442-46dd-96c8-7f8796a0abbf#5-production-considerations">Production Considerations</a></li>
</ol>
<hr>
<h2>1. Tech Stack Selection</h2>
<h3>Core Language &amp; Frameworks</h3>
<pre><code>Primary Language: Python 3.10+
Orchestration: LangChain 0.1.x (mature Hebrew support)
Alternative: LlamaIndex (better for complex retrieval patterns)
API Framework: FastAPI (async support for scalability)
</code></pre>
<h3>LLM Selection (Hebrew Proficiency)</h3>
<p><strong>Tier 1 - Production Ready:</strong></p>
<ul>
<li><strong>Claude 3.5 Sonnet</strong> (Recommended): Excellent Hebrew understanding, context handling, nuanced responses</li>
<li><strong>GPT-4o</strong>: Strong Hebrew, good for mixed Hebrew-English corpora</li>
<li><strong>GPT-4 Turbo</strong>: Reliable Hebrew but higher latency</li>
</ul>
<p><strong>Tier 2 - Cost-Effective:</strong></p>
<ul>
<li><strong>Gemini 1.5 Pro</strong>: Good Hebrew support, 1M token context</li>
<li><strong>Command R+</strong> (Cohere): Multilingual with decent Hebrew</li>
</ul>
<p><strong>Open-Source Options:</strong></p>
<ul>
<li><strong>Dicta-LM</strong> (Hebrew-specific): Best for pure Hebrew, limited resources</li>
<li><strong>mT5-XXL</strong>: Multilingual transformer with Hebrew fine-tuning</li>
<li><strong>Jina Embeddings v2</strong>: Strong multilingual embedding model</li>
</ul>
<h3>Vector Database Selection</h3>

Database | Pros | Cons | Best For
-- | -- | -- | --
ChromaDB ✅ | Free, local-first, simple API | Limited scale (<1M docs) | MVP, Development
Qdrant ✅ | Open-source, excellent filtering, self-hostable | Requires setup | Production, On-premise
Pinecone | Managed, scalable, low-latency | Cost at scale, cloud-only | Enterprise, High-traffic
Weaviate | Hybrid search, GraphQL API | Complex configuration | Advanced retrieval


<hr>
<h2>Quick Start Commands</h2>
<pre><code class="language-bash"># 1. Clone and setup
git clone &lt;your-repo&gt;
cd hebrew_rag
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 2. Configure environment
cp .env.example .env
# Add your ANTHROPIC_API_KEY

# 3. Ingest documents
python scripts/ingest_documents.py

# 4. Start API
uvicorn api.main:app --reload

# 5. Start frontend (separate terminal)
cd frontend
npm install
npm start
</code></pre>
<hr>
<h2>Additional Resources</h2>
<ul>
<li><strong>LangChain Hebrew Documentation</strong>: https://python.langchain.com/docs/</li>
<li><strong>ChromaDB Documentation</strong>: https://docs.trychroma.com/</li>
<li><strong>Qdrant Documentation</strong>: https://qdrant.tech/documentation/</li>
<li><strong>Hebrew NLP Resources</strong>: https://github.com/NNLP-IL/Hebrew-Resources</li>
<li><strong>Anthropic Claude API</strong>: https://docs.anthropic.com/</li>
</ul>
<hr>
<h2>Support &amp; Contribution</h2>
<p>For questions or contributions, please refer to the project repository or contact the development team.</p>
<p><strong>Document Version:</strong> 1.0<br>
<strong>Last Updated:</strong> December 2025<br>
<strong>Target Audience:</strong> Senior Developers, AI Engineers, Solution Architects</p></body></html><!--EndFragment-->
</body>
</html># Hebrew RAG Chatbot: Comprehensive Technical Architecture

## Table of Contents
1. [[Tech Stack Selection](https://claude.ai/chat/fecc1503-d442-46dd-96c8-7f8796a0abbf#1-tech-stack-selection)](#1-tech-stack-selection)
2. [[Data Processing Pipeline](https://claude.ai/chat/fecc1503-d442-46dd-96c8-7f8796a0abbf#2-data-processing-pipeline)](#2-data-processing-pipeline)
3. [[System Architecture](https://claude.ai/chat/fecc1503-d442-46dd-96c8-7f8796a0abbf#3-system-architecture)](#3-system-architecture)
4. [[Implementation Roadmap](https://claude.ai/chat/fecc1503-d442-46dd-96c8-7f8796a0abbf#4-implementation-roadmap)](#4-implementation-roadmap)
5. [[Production Considerations](https://claude.ai/chat/fecc1503-d442-46dd-96c8-7f8796a0abbf#5-production-considerations)](#5-production-considerations)

---

## 1. Tech Stack Selection

### Core Language & Frameworks
```
Primary Language: Python 3.10+
Orchestration: LangChain 0.1.x (mature Hebrew support)
Alternative: LlamaIndex (better for complex retrieval patterns)
API Framework: FastAPI (async support for scalability)
```

### LLM Selection (Hebrew Proficiency)

**Tier 1 - Production Ready:**
- **Claude 3.5 Sonnet** (Recommended): Excellent Hebrew understanding, context handling, nuanced responses
- **GPT-4o**: Strong Hebrew, good for mixed Hebrew-English corpora
- **GPT-4 Turbo**: Reliable Hebrew but higher latency

**Tier 2 - Cost-Effective:**
- **Gemini 1.5 Pro**: Good Hebrew support, 1M token context
- **Command R+** (Cohere): Multilingual with decent Hebrew

**Open-Source Options:**
- **Dicta-LM** (Hebrew-specific): Best for pure Hebrew, limited resources
- **mT5-XXL**: Multilingual transformer with Hebrew fine-tuning
- **Jina Embeddings v2**: Strong multilingual embedding model

### Vector Database Selection

| Database | Pros | Cons | Best For |
|----------|------|------|----------|
| **ChromaDB** ✅ | Free, local-first, simple API | Limited scale (<1M docs) | MVP, Development |
| **Qdrant** ✅ | Open-source, excellent filtering, self-hostable | Requires setup | Production, On-premise |
| **Pinecone** | Managed, scalable, low-latency | Cost at scale, cloud-only | Enterprise, High-traffic |
| **Weaviate** | Hybrid search, GraphQL API | Complex configuration | Advanced retrieval |

**Recommendation:** Start with **ChromaDB** for MVP, migrate to **Qdrant** for production.

### Embedding Models for Hebrew

```python
# Recommended Embedding Models (in order of preference)
EMBEDDING_OPTIONS = {
    "multilingual_e5_large": {
        "model": "intfloat/multilingual-e5-large",
        "dimensions": 1024,
        "hebrew_quality": "excellent",
        "license": "MIT"
    },
    "paraphrase_multilingual": {
        "model": "sentence-transformers/paraphrase-multilingual-mpnet-base-v2",
        "dimensions": 768,
        "hebrew_quality": "very_good",
        "license": "Apache 2.0"
    },
    "labse": {
        "model": "sentence-transformers/LaBSE",
        "dimensions": 768,
        "hebrew_quality": "good",
        "license": "Apache 2.0"
    }
}
```

---

## 2. Data Processing Pipeline

### Phase 1: Text Extraction

```python
from typing import List, Dict
from pathlib import Path
import docx
import PyPDF2
from pdfminer.high_level import extract_text
import chardet

class HebrewDocumentLoader:
    """Handles extraction from multiple document formats with Hebrew support"""
    
    def __init__(self):
        self.supported_formats = {'.pdf', '.docx', '.txt'}
    
    def detect_encoding(self, file_path: Path) -> str:
        """Detect file encoding (critical for Hebrew text)"""
        with open(file_path, 'rb') as f:
            result = chardet.detect(f.read(10000))
            return result['encoding'] or 'utf-8'
    
    def extract_pdf(self, file_path: Path) -> str:
        """Extract text from PDF with Hebrew support"""
        try:
            # Method 1: pdfminer (better for Hebrew)
            text = extract_text(file_path)
            
            # Fallback to PyPDF2 if needed
            if not text.strip():
                with open(file_path, 'rb') as f:
                    reader = PyPDF2.PdfReader(f)
                    text = '\n'.join(page.extract_text() for page in reader.pages)
            
            return self._clean_text(text)
        except Exception as e:
            raise ValueError(f"PDF extraction failed: {e}")
    
    def extract_docx(self, file_path: Path) -> str:
        """Extract text from DOCX (preserves RTL formatting metadata)"""
        doc = docx.Document(file_path)
        text = '\n'.join(paragraph.text for paragraph in doc.paragraphs)
        return self._clean_text(text)
    
    def extract_txt(self, file_path: Path) -> str:
        """Extract text from TXT with encoding detection"""
        encoding = self.detect_encoding(file_path)
        with open(file_path, 'r', encoding=encoding) as f:
            text = f.read()
        return self._clean_text(text)
    
    def _clean_text(self, text: str) -> str:
        """Clean extracted text while preserving Hebrew characters"""
        import unicodedata
        
        # Normalize Unicode (critical for Hebrew)
        text = unicodedata.normalize('NFC', text)
        
        # Remove excessive whitespace but preserve paragraph structure
        lines = [line.strip() for line in text.split('\n')]
        text = '\n'.join(line for line in lines if line)
        
        # Remove non-printable characters except Hebrew range
        text = ''.join(char for char in text 
                      if char.isprintable() or char in '\n\t' or 
                      '\u0590' <= char <= '\u05FF')  # Hebrew Unicode range
        
        return text
```

### Phase 2: Hebrew-Aware Text Chunking

```python
from typing import List, Tuple
import re

class HebrewTextChunker:
    """Intelligent chunking that respects Hebrew sentence boundaries"""
    
    def __init__(
        self,
        chunk_size: int = 1000,
        chunk_overlap: int = 200,
        min_chunk_size: int = 100
    ):
        self.chunk_size = chunk_size
        self.chunk_overlap = chunk_overlap
        self.min_chunk_size = min_chunk_size
        
        # Hebrew sentence delimiters
        self.sentence_endings = re.compile(r'[.!?׃։؟]+')
        
    def split_into_sentences(self, text: str) -> List[str]:
        """Split Hebrew text into sentences"""
        # Split on Hebrew/general punctuation
        sentences = self.sentence_endings.split(text)
        
        # Clean and filter
        sentences = [s.strip() for s in sentences if s.strip()]
        
        return sentences
    
    def chunk_text(self, text: str, metadata: Dict = None) -> List[Dict]:
        """
        Create overlapping chunks that respect Hebrew sentence boundaries
        Returns list of dicts with text and metadata
        """
        sentences = self.split_into_sentences(text)
        chunks = []
        current_chunk = []
        current_length = 0
        
        for sentence in sentences:
            sentence_length = len(sentence)
            
            # If adding this sentence exceeds chunk_size, save current chunk
            if current_length + sentence_length > self.chunk_size and current_chunk:
                chunk_text = ' '.join(current_chunk)
                chunks.append({
                    'text': chunk_text,
                    'metadata': {
                        **(metadata or {}),
                        'chunk_size': len(chunk_text),
                        'language': 'hebrew'
                    }
                })
                
                # Calculate overlap: keep last few sentences
                overlap_text = ' '.join(current_chunk)
                overlap_length = 0
                overlap_sentences = []
                
                for sent in reversed(current_chunk):
                    if overlap_length + len(sent) <= self.chunk_overlap:
                        overlap_sentences.insert(0, sent)
                        overlap_length += len(sent)
                    else:
                        break
                
                current_chunk = overlap_sentences
                current_length = overlap_length
            
            current_chunk.append(sentence)
            current_length += sentence_length
        
        # Add final chunk
        if current_chunk:
            chunk_text = ' '.join(current_chunk)
            if len(chunk_text) >= self.min_chunk_size:
                chunks.append({
                    'text': chunk_text,
                    'metadata': {
                        **(metadata or {}),
                        'chunk_size': len(chunk_text),
                        'language': 'hebrew'
                    }
                })
        
        return chunks
```

---

## 3. System Architecture

### High-Level Flow Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                     DOCUMENT INGESTION LAYER                     │
├─────────────────────────────────────────────────────────────────┤
│  PDF/DOCX/TXT → Encoding Detection → Text Extraction → Cleaning │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    TEXT PROCESSING LAYER                         │
├─────────────────────────────────────────────────────────────────┤
│  Hebrew Sentence Splitting → Intelligent Chunking → Metadata    │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                     EMBEDDING LAYER                              │
├─────────────────────────────────────────────────────────────────┤
│  Multilingual-E5-Large → Vector Generation (1024-dim)           │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   VECTOR STORAGE LAYER                           │
├─────────────────────────────────────────────────────────────────┤
│  ChromaDB/Qdrant → Indexed Storage → Metadata Filtering         │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │
┌────────────────────────────┴────────────────────────────────────┐
│                      QUERY PROCESSING                            │
├─────────────────────────────────────────────────────────────────┤
│  User Query (Hebrew) → Query Embedding → Similarity Search      │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    RETRIEVAL LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│  Top-K Chunks (k=4-6) → Re-ranking → Context Assembly           │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   GENERATION LAYER                               │
├─────────────────────────────────────────────────────────────────┤
│  Prompt Template → Claude/GPT-4 → Hebrew Response Generation    │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    USER INTERFACE                                │
├─────────────────────────────────────────────────────────────────┤
│  FastAPI Backend → WebSocket/REST → React Frontend (RTL)        │
└─────────────────────────────────────────────────────────────────┘
```

### Complete RAG Implementation

```python
from langchain.embeddings import HuggingFaceEmbeddings
from langchain.vectorstores import Chroma
from langchain.chat_models import ChatAnthropic
from langchain.prompts import ChatPromptTemplate
from langchain.schema.runnable import RunnablePassthrough
from langchain.schema.output_parser import StrOutputParser
import chromadb
from typing import List, Dict

class HebrewRAGSystem:
    """Production-ready Hebrew RAG system"""
    
    def __init__(
        self,
        embedding_model: str = "intfloat/multilingual-e5-large",
        llm_model: str = "claude-3-5-sonnet-20241022",
        chroma_persist_dir: str = "./chroma_db",
        collection_name: str = "hebrew_docs"
    ):
        # Initialize embedding model
        self.embeddings = HuggingFaceEmbeddings(
            model_name=embedding_model,
            model_kwargs={'device': 'cpu'},  # Use 'cuda' if GPU available
            encode_kwargs={
                'normalize_embeddings': True,
                'batch_size': 32
            }
        )
        
        # Initialize Chroma vector store
        self.chroma_client = chromadb.PersistentClient(path=chroma_persist_dir)
        self.vectorstore = Chroma(
            client=self.chroma_client,
            collection_name=collection_name,
            embedding_function=self.embeddings
        )
        
        # Initialize LLM (Claude)
        self.llm = ChatAnthropic(
            model=llm_model,
            temperature=0.1,  # Low temp for factual responses
            max_tokens=2048
        )
        
        # Hebrew-aware prompt template
        self.prompt_template = ChatPromptTemplate.from_messages([
            ("system", """אתה עוזר AI מומחה שמשיב על שאלות בעברית על סמך מסמכים שסופקו.

הנחיות חשובות:
1. השב רק על סמך המידע שסופק בהקשר
2. אם המידע לא מספיק, אמר זאת בבירור
3. צטט את המקורות הרלוונטיים כשאפשר
4. השב בעברית תקינה וברורה
5. אל תמציא מידע שלא מופיע במסמכים

הקשר מהמסמכים:
{context}"""),
            ("human", "{question}")
        ])
    
    def ingest_documents(
        self,
        documents: List[Dict[str, any]],
        batch_size: int = 100
    ):
        """
        Ingest documents into vector store
        documents format: [{'text': '...', 'metadata': {...}}, ...]
        """
        texts = [doc['text'] for doc in documents]
        metadatas = [doc.get('metadata', {}) for doc in documents]
        
        # Add documents in batches
        for i in range(0, len(texts), batch_size):
            batch_texts = texts[i:i+batch_size]
            batch_metadatas = metadatas[i:i+batch_size]
            
            self.vectorstore.add_texts(
                texts=batch_texts,
                metadatas=batch_metadatas
            )
        
        print(f"Ingested {len(texts)} document chunks")
    
    def retrieve_context(
        self,
        query: str,
        k: int = 5,
        score_threshold: float = 0.5
    ) -> List[Dict]:
        """Retrieve relevant context with similarity scores"""
        results = self.vectorstore.similarity_search_with_relevance_scores(
            query=query,
            k=k
        )
        
        # Filter by threshold and format
        relevant_docs = [
            {
                'text': doc.page_content,
                'metadata': doc.metadata,
                'score': score
            }
            for doc, score in results
            if score >= score_threshold
        ]
        
        return relevant_docs
    
    def generate_answer(
        self,
        query: str,
        k: int = 5,
        return_sources: bool = True
    ) -> Dict:
        """Generate answer using RAG pipeline"""
        
        # Retrieve relevant documents
        relevant_docs = self.retrieve_context(query, k=k)
        
        if not relevant_docs:
            return {
                'answer': 'לא נמצא מידע רלוונטי במסמכים לשאלה זו.',
                'sources': []
            }
        
        # Format context
        context = "\n\n---\n\n".join([
            f"מקור {i+1}:\n{doc['text']}"
            for i, doc in enumerate(relevant_docs)
        ])
        
        # Build RAG chain
        rag_chain = (
            {"context": lambda x: context, "question": RunnablePassthrough()}
            | self.prompt_template
            | self.llm
            | StrOutputParser()
        )
        
        # Generate answer
        answer = rag_chain.invoke(query)
        
        result = {'answer': answer}
        
        if return_sources:
            result['sources'] = [
                {
                    'text': doc['text'][:200] + '...',  # Preview
                    'metadata': doc['metadata'],
                    'relevance_score': doc['score']
                }
                for doc in relevant_docs
            ]
        
        return result
    
    def hybrid_search(
        self,
        query: str,
        k: int = 5,
        alpha: float = 0.7  # Weight for semantic vs keyword
    ) -> List[Dict]:
        """
        Hybrid search combining semantic and keyword matching
        (Advanced retrieval strategy)
        """
        # Semantic search
        semantic_results = self.vectorstore.similarity_search_with_relevance_scores(
            query=query,
            k=k*2  # Get more for re-ranking
        )
        
        # Keyword matching (simple implementation)
        query_words = set(query.split())
        keyword_scores = {}
        
        for doc, sem_score in semantic_results:
            doc_words = set(doc.page_content.split())
            keyword_overlap = len(query_words & doc_words) / len(query_words)
            
            # Combine scores
            combined_score = (alpha * sem_score) + ((1 - alpha) * keyword_overlap)
            keyword_scores[doc.page_content] = {
                'doc': doc,
                'score': combined_score
            }
        
        # Sort by combined score and return top k
        sorted_results = sorted(
            keyword_scores.values(),
            key=lambda x: x['score'],
            reverse=True
        )[:k]
        
        return [
            {
                'text': item['doc'].page_content,
                'metadata': item['doc'].metadata,
                'score': item['score']
            }
            for item in sorted_results
        ]
```

---

## 4. Implementation Roadmap (8-Week MVP)

### **Week 1-2: Foundation & Data Pipeline**

#### Project Structure
```
hebrew_rag/
├── src/
│   ├── __init__.py
│   ├── document_loader.py      # HebrewDocumentLoader
│   ├── text_processor.py       # HebrewTextChunker
│   ├── embeddings.py           # Embedding utilities
│   ├── vectorstore.py          # Vector DB operations
│   └── rag_system.py           # HebrewRAGSystem
├── api/
│   ├── __init__.py
│   └── main.py                 # FastAPI application
├── frontend/
│   └── src/                    # React app (RTL support)
├── tests/
│   ├── test_loader.py
│   └── test_chunker.py
├── data/
│   ├── raw/                    # Upload documents here
│   └── processed/              # Processed chunks
├── models/
│   └── embeddings/             # Downloaded embedding models
├── requirements.txt
├── config.yaml
└── README.md
```

#### Week 1 Tasks:
```bash
# Setup environment
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Install dependencies
pip install langchain chromadb sentence-transformers
pip install anthropic openai  # LLM providers
pip install PyPDF2 pdfminer.six python-docx chardet
pip install fastapi uvicorn websockets
pip install python-multipart  # File uploads
```

#### Week 2 Tasks:
- Implement `HebrewDocumentLoader` (code above)
- Implement `HebrewTextChunker` (code above)
- Unit tests for both components
- Test with sample Hebrew documents

### **Week 3-4: Embedding & Vector Storage**

```python
# scripts/ingest_documents.py
import yaml
from pathlib import Path
from src.document_loader import HebrewDocumentLoader
from src.text_processor import HebrewTextChunker
from src.rag_system import HebrewRAGSystem

def ingest_pipeline(config_path: str = "config.yaml"):
    """Complete ingestion pipeline"""
    
    # Load configuration
    with open(config_path) as f:
        config = yaml.safe_load(f)
    
    # Initialize components
    loader = HebrewDocumentLoader()
    chunker = HebrewTextChunker(
        chunk_size=config['chunking']['chunk_size'],
        chunk_overlap=config['chunking']['overlap']
    )
    rag_system = HebrewRAGSystem(
        embedding_model=config['embeddings']['model'],
        chroma_persist_dir=config['vectorstore']['persist_dir']
    )
    
    # Process documents
    data_dir = Path(config['data']['raw_dir'])
    all_chunks = []
    
    for file_path in data_dir.rglob('*'):
        if file_path.suffix.lower() in {'.pdf', '.docx', '.txt'}:
            print(f"Processing: {file_path.name}")
            
            # Extract text
            if file_path.suffix == '.pdf':
                text = loader.extract_pdf(file_path)
            elif file_path.suffix == '.docx':
                text = loader.extract_docx(file_path)
            else:
                text = loader.extract_txt(file_path)
            
            # Chunk text
            chunks = chunker.chunk_text(
                text,
                metadata={
                    'source': file_path.name,
                    'file_type': file_path.suffix,
                    'file_path': str(file_path)
                }
            )
            
            all_chunks.extend(chunks)
    
    # Ingest into vector store
    print(f"\nIngesting {len(all_chunks)} chunks...")
    rag_system.ingest_documents(all_chunks)
    print("Ingestion complete!")

if __name__ == "__main__":
    ingest_pipeline()
```

#### config.yaml:
```yaml
data:
  raw_dir: "./data/raw"
  processed_dir: "./data/processed"

embeddings:
  model: "intfloat/multilingual-e5-large"
  device: "cpu"  # Change to "cuda" if GPU available

vectorstore:
  type: "chromadb"
  persist_dir: "./chroma_db"
  collection_name: "hebrew_docs"

chunking:
  chunk_size: 1000
  overlap: 200
  min_chunk_size: 100

llm:
  provider: "anthropic"
  model: "claude-3-5-sonnet-20241022"
  temperature: 0.1
  max_tokens: 2048

retrieval:
  top_k: 5
  score_threshold: 0.5
  use_hybrid_search: false
```

### **Week 5-6: API Development**

```python
# api/main.py
from fastapi import FastAPI, UploadFile, File, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
from typing import List, Optional
import yaml
from pathlib import Path
import sys

sys.path.append(str(Path(__file__).parent.parent))
from src.rag_system import HebrewRAGSystem
from src.document_loader import HebrewDocumentLoader
from src.text_processor import HebrewTextChunker

app = FastAPI(title="Hebrew RAG API")

# CORS for frontend
app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],  # Restrict in production
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Load config
with open("config.yaml") as f:
    config = yaml.safe_load(f)

# Initialize RAG system
rag_system = HebrewRAGSystem(
    embedding_model=config['embeddings']['model'],
    llm_model=config['llm']['model'],
    chroma_persist_dir=config['vectorstore']['persist_dir']
)

class QueryRequest(BaseModel):
    question: str
    top_k: Optional[int] = 5
    return_sources: Optional[bool] = True

class QueryResponse(BaseModel):
    answer: str
    sources: Optional[List[dict]] = None

@app.post("/query", response_model=QueryResponse)
async def query_documents(request: QueryRequest):
    """Query the RAG system"""
    try:
        result = rag_system.generate_answer(
            query=request.question,
            k=request.top_k,
            return_sources=request.return_sources
        )
        return QueryResponse(**result)
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/upload")
async def upload_document(file: UploadFile = File(...)):
    """Upload and ingest a new document"""
    try:
        # Save file temporarily
        temp_path = Path(f"./temp/{file.filename}")
        temp_path.parent.mkdir(exist_ok=True)
        
        with open(temp_path, 'wb') as f:
            content = await file.read()
            f.write(content)
        
        # Process document
        loader = HebrewDocumentLoader()
        
        if temp_path.suffix == '.pdf':
            text = loader.extract_pdf(temp_path)
        elif temp_path.suffix == '.docx':
            text = loader.extract_docx(temp_path)
        else:
            text = loader.extract_txt(temp_path)
        
        # Chunk and ingest
        chunker = HebrewTextChunker(
            chunk_size=config['chunking']['chunk_size'],
            chunk_overlap=config['chunking']['overlap']
        )
        
        chunks = chunker.chunk_text(
            text,
            metadata={'source': file.filename}
        )
        
        rag_system.ingest_documents(chunks)
        
        # Cleanup
        temp_path.unlink()
        
        return {
            "message": f"Successfully ingested {file.filename}",
            "chunks_created": len(chunks)
        }
    
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.get("/health")
async def health_check():
    return {"status": "healthy"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

### **Week 7: Frontend Development (RTL Support)**

```jsx
// frontend/src/App.jsx
import React, { useState } from 'react';
import { Box, TextField, Button, Paper, Typography, CircularProgress } from '@mui/material';
import { createTheme, ThemeProvider } from '@mui/material/styles';
import rtlPlugin from 'stylis-plugin-rtl';
import { prefixer } from 'stylis';
import { CacheProvider } from '@emotion/react';
import createCache from '@emotion/cache';

// RTL support for MUI
const cacheRtl = createCache({
  key: 'muirtl',
  stylisPlugins: [prefixer, rtlPlugin],
});

const theme = createTheme({
  direction: 'rtl',
  typography: {
    fontFamily: 'Rubik, Arial, sans-serif',  // Hebrew-friendly font
  },
});

function App() {
  const [question, setQuestion] = useState('');
  const [answer, setAnswer] = useState(null);
  const [loading, setLoading] = useState(false);

  const handleQuery = async () => {
    setLoading(true);
    try {
      const response = await fetch('http://localhost:8000/query', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          question,
          top_k: 5,
          return_sources: true
        })
      });
      const data = await response.json();
      setAnswer(data);
    } catch (error) {
      console.error('Error:', error);
    }
    setLoading(false);
  };

  return (
    <CacheProvider value={cacheRtl}>
      <ThemeProvider theme={theme}>
        <Box dir="rtl" sx={{ p: 4, maxWidth: 1000, margin: '0 auto' }}>
          <Typography variant="h3" gutterBottom>
            צ'אטבוט RAG בעברית
          </Typography>
          
          <Paper sx={{ p: 3, mb: 3 }}>
            <TextField
              fullWidth
              multiline
              rows={3}
              value={question}
              onChange={(e) => setQuestion(e.target.value)}
              placeholder="שאל שאלה על המסמכים..."
              variant="outlined"
              sx={{ mb: 2 }}
            />
            <Button
              variant="contained"
              onClick={handleQuery}
              disabled={loading || !question}
            >
              {loading ? <CircularProgress size={24} /> : 'שלח שאלה'}
            </Button>
          </Paper>

          {answer && (
            <Paper sx={{ p: 3 }}>
              <Typography variant="h6" gutterBottom>תשובה:</Typography>
              <Typography paragraph>{answer.answer}</Typography>
              
              {answer.sources && (
                <>
                  <Typography variant="h6" gutterBottom sx={{ mt: 3 }}>
                    מקורות:
                  </Typography>
                  {answer.sources.map((source, idx) => (
                    <Paper key={idx} sx={{ p: 2, mb: 2, bgcolor: 'grey.100' }}>
                      <Typography variant="body2">{source.text}</Typography>
                      <Typography variant="caption" color="text.secondary">
                        רלוונטיות: {(source.relevance_score * 100).toFixed(1)}%
                      </Typography>
                    </Paper>
                  ))}
                </>
              )}
            </Paper>
          )}
        </Box>
      </ThemeProvider>
    </CacheProvider>
  );
}

export default App;
```

#### Frontend package.json:
```json
{
  "name": "hebrew-rag-frontend",
  "version": "1.0.0",
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "@mui/material": "^5.14.0",
    "@emotion/react": "^11.11.0",
    "@emotion/styled": "^11.11.0",
    "@emotion/cache": "^11.11.0",
    "stylis": "^4.3.0",
    "stylis-plugin-rtl": "^2.1.1"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build"
  }
}
```

### **Week 8: Testing & Optimization**

```python
# tests/test_rag_system.py
import pytest
from src.rag_system import HebrewRAGSystem

@pytest.fixture
def rag_system():
    return HebrewRAGSystem()

def test_hebrew_query(rag_system):
    """Test Hebrew query processing"""
    query = "מהו מגילת העצמאות?"
    result = rag_system.generate_answer(query)
    
    assert 'answer' in result
    assert len(result['answer']) > 0
    assert isinstance(result['sources'], list)

def test_encoding_handling(rag_system):
    """Test UTF-8 and RTL handling"""
    hebrew_text = "שלום עולם! זהו טקסט לבדיקה."
    chunks = rag_system.chunker.chunk_text(hebrew_text)
    
    assert all('עולם' in chunk['text'] for chunk in chunks if 'עולם' in hebrew_text)

# Performance benchmarks
def test_retrieval_latency(rag_system):
    """Ensure retrieval is under 500ms"""
    import time
    
    query = "מה כתוב במסמך?"
    start = time.time()
    rag_system.retrieve_context(query, k=5)
    latency = time.time() - start
    
    assert latency < 0.5, f"Retrieval took {latency:.2f}s (should be <0.5s)"
```

#### requirements.txt:
```
# Core dependencies
langchain==0.1.0
chromadb==0.4.22
sentence-transformers==2.3.1
anthropic==0.18.0
openai==1.10.0

# Document processing
PyPDF2==3.0.1
pdfminer.six==20221105
python-docx==1.1.0
chardet==5.2.0

# API
fastapi==0.109.0
uvicorn[standard]==0.27.0
python-multipart==0.0.6
websockets==12.0

# Utilities
pyyaml==6.0.1
pydantic==2.5.3
python-dotenv==1.0.0

# Testing
pytest==7.4.4
pytest-asyncio==0.23.3

# Monitoring (optional)
prometheus-client==0.19.0
```

---

## 5. Production Considerations

### Scaling Strategy

#### docker-compose.yml
```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - ANTHROPIC_API_KEY=${ANTHROPIC_API_KEY}
    volumes:
      - ./chroma_db:/app/chroma_db
    deploy:
      replicas: 3  # Load balancing
      
  qdrant:
    image: qdrant/qdrant:latest
    ports:
      - "6333:6333"
    volumes:
      - qdrant_storage:/qdrant/storage
      
  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    depends_on:
      - api

volumes:
  qdrant_storage:
```

#### Dockerfile
```dockerfile
FROM python:3.11-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc g++ \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application
COPY . .

# Expose port
EXPOSE 8000

# Run application
CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Monitoring & Observability

```python
# Add to api/main.py
from prometheus_client import Counter, Histogram, make_asgi_app
import time

# Metrics
query_counter = Counter('rag_queries_total', 'Total RAG queries')
query_latency = Histogram('rag_query_latency_seconds', 'Query latency')
error_counter = Counter('rag_errors_total', 'Total errors')

# Mount metrics endpoint
metrics_app = make_asgi_app()
app.mount("/metrics", metrics_app)

@app.post("/query")
async def query_documents(request: QueryRequest):
    query_counter.inc()
    start_time = time.time()
    
    try:
        result = rag_system.generate_answer(
            query=request.question,
            k=request.top_k,
            return_sources=request.return_sources
        )
        query_latency.observe(time.time() - start_time)
        return result
    except Exception as e:
        error_counter.inc()
        raise HTTPException(status_code=500, detail=str(e))
```

### Cost Optimization Strategies

1. **Caching Layer**
```python
import redis
import hashlib
import json

class QueryCache:
    def __init__(self, redis_url: str = "redis://localhost:6379"):
        self.redis_client = redis.from_url(redis_url)
        self.ttl = 3600  # 1 hour cache
    
    def get_cache_key(self, query: str) -> str:
        return hashlib.md5(query.encode()).hexdigest()
    
    def get(self, query: str):
        key = self.get_cache_key(query)
        cached = self.redis_client.get(key)
        return json.loads(cached) if cached else None
    
    def set(self, query: str, result: dict):
        key = self.get_cache_key(query)
        self.redis_client.setex(key, self.ttl, json.dumps(result))
```

2. **Adaptive Model Selection**
```python
def select_llm_based_on_complexity(query: str) -> str:
    """Choose LLM based on query complexity"""
    if len(query.split()) < 10:
        return "gpt-4o-mini"  # Cheaper for simple queries
    elif any(word in query for word in ["נתח", "השווה", "הסבר"]):
        return "claude-3-5-sonnet-20241022"  # Complex analysis
    else:
        return "gpt-4o"  # Balanced option
```

3. **Batch Processing**
```python
from apscheduler.schedulers.background import BackgroundScheduler

def schedule_batch_ingestion():
    """Schedule document ingestion during off-peak hours"""
    scheduler = BackgroundScheduler()
    scheduler.add_job(
        ingest_pending_documents,
        'cron',
        hour=2,  # 2 AM
        minute=0
    )
    scheduler.start()
```

### Performance Benchmarks (Expected)

| Metric | Target | Notes |
|--------|--------|-------|
| Document Ingestion | 50 docs/min | Depends on doc size |
| Query Latency (p95) | <2s | Including LLM generation |
| Retrieval Latency (p95) | <300ms | Vector search only |
| Concurrent Users | 100+ | With 3 API replicas |
| Embedding Throughput | 1000 chunks/min | CPU-based |

### Security Best Practices

```python
# api/auth.py
from fastapi import Security, HTTPException
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
import jwt

security = HTTPBearer()

def verify_token(credentials: HTTPAuthorizationCredentials = Security(security)):
    try:
        token = credentials.credentials
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        return payload
    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="Token expired")
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Invalid token")

# Protect endpoints
@app.post("/query")
async def query_documents(
    request: QueryRequest,
    user = Depends(verify_token)
):
    # Your logic here
    pass
```

### Migration Path: ChromaDB → Qdrant

```python
# scripts/migrate_to_qdrant.py
from qdrant_client import QdrantClient
from qdrant_client.models import Distance, VectorParams
import chromadb

def migrate_chromadb_to_qdrant():
    """Migrate existing ChromaDB data to Qdrant"""
    
    # Initialize clients
    chroma_client = chromadb.PersistentClient(path="./chroma_db")
    qdrant_client = QdrantClient(url="http://localhost:6333")
    
    # Get ChromaDB collection
    chroma_collection = chroma_client.get_collection("hebrew_docs")
    
    # Create Qdrant collection
    qdrant_client.create_collection(
        collection_name="hebrew_docs",
        vectors_config=VectorParams(size=1024, distance=Distance.COSINE)
    )
    
    # Migrate data in batches
    batch_size = 100
    all_data = chroma_collection.get(include=['embeddings', 'metadatas', 'documents'])
    
    for i in range(0, len(all_data['ids']), batch_size):
        batch_ids = all_data['ids'][i:i+batch_size]
        batch_vectors = all_data['embeddings'][i:i+batch_size]
        batch_payloads = [
            {
                'text': doc,
                'metadata': meta
            }
            for doc, meta in zip(
                all_data['documents'][i:i+batch_size],
                all_data['metadatas'][i:i+batch_size]
            )
        ]
        
        qdrant_client.upsert(
            collection_name="hebrew_docs",
            points=[
                {
                    'id': idx,
                    'vector': vector,
                    'payload': payload
                }
                for idx, (vector, payload) in enumerate(zip(batch_vectors, batch_payloads), start=i)
            ]
        )
    
    print(f"Migrated {len(all_data['ids'])} documents to Qdrant")
```

---

## Summary of Key Decisions

| Component | Choice | Rationale |
|-----------|--------|-----------|
| **Embedding** | Multilingual-E5-Large | Best Hebrew performance, open-source |
| **Vector DB** | ChromaDB → Qdrant | Easy MVP, scalable production path |
| **LLM** | Claude 3.5 Sonnet | Superior Hebrew understanding |
| **Framework** | LangChain | Mature ecosystem, good docs |
| **Chunking** | Sentence-boundary aware | Respects Hebrew grammar |
| **API** | FastAPI | Async, high-performance |
| **Frontend** | React + MUI (RTL) | Production-ready RTL support |

---

## Quick Start Commands

```bash
# 1. Clone and setup
git clone <your-repo>
cd hebrew_rag
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# 2. Configure environment
cp .env.example .env
# Add your ANTHROPIC_API_KEY

# 3. Ingest documents
python scripts/ingest_documents.py

# 4. Start API
uvicorn api.main:app --reload

# 5. Start frontend (separate terminal)
cd frontend
npm install
npm start
```

---

## Additional Resources

- **LangChain Hebrew Documentation**: https://python.langchain.com/docs/
- **ChromaDB Documentation**: https://docs.trychroma.com/
- **Qdrant Documentation**: https://qdrant.tech/documentation/
- **Hebrew NLP Resources**: https://github.com/NNLP-IL/Hebrew-Resources
- **Anthropic Claude API**: https://docs.anthropic.com/

---

## Support & Contribution

For questions or contributions, please refer to the project repository or contact the development team.

**Document Version:** 1.0  
**Last Updated:** December 2025  
**Target Audience:** Senior Developers, AI Engineers, Solution Architects