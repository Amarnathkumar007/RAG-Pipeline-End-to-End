# Simple Local RAG (Notebook)

This project demonstrates a local Retrieval-Augmented Generation (RAG) workflow using a notebook-first approach.

Main notebook:
- `00-simple-local-rag.ipynb`

You will process a PDF, split text into chunks, create embeddings, retrieve the most relevant chunks for a query, and generate answers with a local LLM.

## What This Notebook Covers

1. Download and parse a PDF with PyMuPDF.
2. Split text into sentence groups/chunks.
3. Compute text embeddings with `sentence-transformers`.
4. Run similarity search over embeddings.
5. Build prompts from retrieved context.
6. Generate answers with a local Hugging Face model.

## Requirements

- Python 3.10+ (3.11 recommended)
- Optional but recommended: NVIDIA GPU for faster embedding and generation

## Setup

### 1. Create and activate a virtual environment

Windows (PowerShell):

```powershell
python -m venv venv
./venv/Scripts/Activate.ps1
```

Linux/macOS:

```bash
python -m venv venv
source venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

If needed, install a CUDA-enabled PyTorch build from:
https://pytorch.org/get-started/locally/

### 3. Launch the notebook

```bash
jupyter notebook
```

Then open:
- `00-simple-local-rag.ipynb`


## Notes

- Some model downloads require Hugging Face authentication.
- First run can take longer due to model and package downloads.
- If you run on CPU, embedding and generation will be slower.




