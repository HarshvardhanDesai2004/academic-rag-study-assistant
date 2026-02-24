---

# Intelligent Academic Retrieval System

---

##  Overview


It combines:

*  Sentence-based chunking
*  Semantic search (Sentence Transformers)
*  Prompt Engineering
*  Keyword search (TF-IDF)
*  Hybrid ranking
*  Persistent vector storage (ChromaDB)

The system is designed to handle **real-world noisy academic text** and improve retrieval accuracy through hybrid search.

---

#  Setup Instructions

---

## 1 Prerequisites

Make sure you have:

* **Python 3.9 or higher**
* pip (Python package manager)
* Git (optional, for cloning)

You can check your Python version:

```bash
python --version
```

---

## 2️ Clone the Repository (Optional)

```bash
git clone https://github.com/HarshvardhanDesai2004/academic-rag-study-assistant.git
cd academic-rag-study-assistant
```

Or manually download and extract the project folder.

---

## 3 Create Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**Mac/Linux**

```bash
source venv/bin/activate
```

---

## 4 Install Dependencies

Install all required packages:

```bash
pip install -r requirements.txt
```

If installing manually, required libraries include:

```bash
pip install sentence-transformers chromadb scikit-learn nltk numpy jupyter
```

---

## 5 NLTK Setup (Required for Sentence Chunking)

Run this once in Python:

```python
import nltk
nltk.download('punkt')
```

---

##  API Keys (If Using LLM for Final Generation)

If you integrate an LLM (e.g., OpenAI API), store your API key securely.

### Option A — Environment Variable (Recommended)

**Windows**

```bash
setx OPENAI_API_KEY "your_api_key_here"
```

**Mac/Linux**

```bash
export OPENAI_API_KEY="your_api_key_here"
```

Then access it in Python:

```python
import os
api_key = os.getenv("OPENAI_API_KEY")
```

 Never hardcode API keys in notebooks or push them to GitHub.

If you are not using an LLM (retrieval only), this step is not required.

---

#  Project Structure

```
academic-rag-study-assistant/
│
├── notebooks/
│   ├── 01_data_analysis.ipynb
│   ├── 02_baseline_rag.ipynb
│   ├── 03_experiments.ipynb
│
├── data/
│   ├── database & fundamentals.pdf
│   ├── sql & relational_algebra.pdf
│   ├── normalization.pdf
│   ├── indexing & storage.pdf
│   ├── transaction & concurrency.pdf
│   ├── recovery System.pdf 
│
├── chroma_storage/
├── 04_Real_World_Challenges.md
├── README.md
├── requirements.txt
```

---

#  How to Run the Project

---

## Step 1 — Start Jupyter Notebook

From the project root:

```bash
jupyter notebook
```

---

## Step 2 — Run Notebooks in Order

Run them sequentially:
### Install all reqired Dependancies from 01_Install_Dependancies.ipynb

### 1 `01_data_analysis.ipynb`

* Loads and cleans academic DBMS text
* Performs preprocessing
* Implements sentence-based chunking

Expected Output:

* Cleaned text
* Generated text chunks
* Chunk statistics



This project works on scanned PDFs" so i have use pdf2image + OCR  this to extract content 
But if project want to globally run so i have put all the ways to extract text based on type of file we can use 

 Universal Document Loader (Production Ready)

Here is a clean global ingestion function:

import os
import fitz  # PyMuPDF
from pdf2image import convert_from_path
import easyocr
from docx import Document
from bs4 import BeautifulSoup

def load_document(file_path):
    ext = os.path.splitext(file_path)[1].lower()

    if ext == ".pdf":
        return extract_pdf(file_path)
    
    elif ext == ".docx":
        return extract_docx(file_path)
    
    elif ext == ".txt":
        return extract_txt(file_path)
    
    elif ext == ".md":
        return extract_txt(file_path)
    
    elif ext == ".html":
        return extract_html(file_path)
    
    else:
        raise ValueError("Unsupported file format")


📄 PDF Extraction Logic (Auto Detect Scanned vs Text)

def extract_pdf(file_path):
    doc = fitz.open(file_path)
    text = ""

    # Try text extraction first
    for page in doc:
        text += page.get_text()

    if text.strip():  
        print("Detected text-based PDF.")
        return text
    
    # If empty → use OCR
    print("Detected scanned PDF. Using OCR...")
    reader = easyocr.Reader(['en'])
    pages = convert_from_path(file_path)

    ocr_text = ""
    for page in pages:
        result = reader.readtext(page, detail=0)
        ocr_text += " ".join(result)

    return ocr_text


📄 DOCX Extraction
def extract_docx(file_path):
    doc = Document(file_path)
    return "\n".join([para.text for para in doc.paragraphs])


📄 TXT / MD
def extract_txt(file_path):
    with open(file_path, "r", encoding="utf-8") as f:
        return f.read()


📄 HTML
def extract_html(file_path):
    with open(file_path, "r", encoding="utf-8") as f:
        soup = BeautifulSoup(f, "html.parser")
        return soup.get_text()
        
 Final Global Pipeline

Now your ingestion becomes:

text = load_document("Database Fundamentals.pdf")

cleaned_text = clean_text(text)

chunks = sentence_chunk(cleaned_text)

embeddings = embedding_model.encode(chunks)

---

### 2️ `02_baseline_rag.ipynb`

* Generates embeddings
* Stores vectors in ChromaDB
* Runs semantic search queries

Expected Output:

* Vector collection created
* Top-k semantic search results
* Retrieved relevant chunks

---

### 3️ `03_experiments.ipynb`

* Compares chunk sizes (400 vs 600)
* Tests different `top_k` values
* Implements Hybrid Search (Semantic + TF-IDF)

Expected Output:

* Comparison results
* Ranked retrieval results
* Hybrid outperforming semantic-only search

---

#  Expected System Behavior

For a query like:

```
"What is normalization and its types?"
```

The system should:

1. Retrieve chunks discussing:

   * 1NF, 2NF, 3NF, BCNF
   * Functional dependencies
2. Rank them effectively using hybrid scoring
3. Return structured and context-rich results

For comparison queries:

```
"Difference between file system and DBMS"
```

Hybrid search should:

* Retrieve both file system limitations
* AND DBMS advantages
* Provide balanced comparison content

---

#  ChromaDB Storage

Vector embeddings are stored locally in:

```
chroma_storage/
```

If you want to reset the database:

* Delete the `chroma_storage` folder
* Re-run the baseline notebook

---

#  Troubleshooting

### Issue: NLTK punkt error

Run:

```python
nltk.download('punkt')
```

### Issue: ChromaDB collection already exists

Delete the storage folder and rerun.

### Issue: Slow embedding generation

This is normal for large documents. Consider:

* Smaller chunks
* GPU acceleration (if available)

---

#  System Configuration (Best Found)

| Parameter      | Best Value     |
| -------------- | -------------- |
| Chunk Size     | 600 chars      |
| Chunk Strategy | Sentence-based |
| Top-K          | 3              |
| Retrieval Mode | Hybrid         |
| Hybrid Alpha   | 0.5            |

---

#  Future Improvements

* Replace TF-IDF with BM25
* Add Cross-Encoder re-ranking
* Add evaluation metrics (Precision@K, MRR)
* Build Streamlit UI
* Add query expansion
* Full LLM-based answer synthesis

---

