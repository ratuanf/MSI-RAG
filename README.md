# Week 11 Hands-on: Build a Small RAG

In this hands-on you build a small RAG system for a fictional bank, Bank Arunika. It answers a loan officer's questions from the bank's own documents and shows the source.

## 1. What is in this project

| Path | Content |
|---|---|
| `hands-on-rag.ipynb` | The hands-on notebook. Run it from top to bottom. |
| `bank_arunika_docs/` | The documents of Bank Arunika (section 4). |
| `pyproject.toml`, `uv.lock`, `.python-version` | The Python packages and their versions, for uv. |
| `requirements.txt` | The same packages, only if you cannot use uv. |

## 2. Notebook contents

| Section | Content | Slides |
|---|---|---|
| 1 | Setup: packages, documents, models | |
| 2 | Build the RAG: indexing, retrieval, generation | How RAG Works, Chunking, Embeddings, The Vector Database, Vector Search, What the LLM Receives |
| 3 | Compare the answer without RAG and with RAG | What Is RAG? |
| 4 | Check the source and filter on metadata | The Vector Database, Relevant but Wrong |
| 5 | Summary | |

## 3. How to run

The notebook uses two models. Both run on your own laptop.

1. **Embedding model** `all-MiniLM-L6-v2` runs inside the notebook. It is downloaded the first time (about 90 MB).
2. **LLM** `qwen2.5:1.5b` runs in Ollama (about 1 GB). Everyone uses this same small model, so the results can be compared.

### 3.1 Install and start Ollama

Skip this part if `ollama --version` already works in a terminal.

**Windows**
1. Download the installer from [ollama.com/download/windows](https://ollama.com/download/windows) (`OllamaSetup.exe`) and run it.
2. Ollama then runs in the background. Its icon appears in the system tray.

**macOS**
1. Download `Ollama.dmg` from [ollama.com/download](https://ollama.com/download), open it and drag Ollama into *Applications*.
2. Open the Ollama app once so that it runs in the background.

**Linux**
```bash
curl -fsSL https://ollama.com/install.sh | sh
```

**Check that it works.** Close and reopen the terminal, then run:
```bash
ollama --version
```
Open [http://127.0.0.1:11434](http://127.0.0.1:11434) in your browser. It should say `Ollama is running`. If it does not, open the Ollama app or run this in a terminal:
```bash
ollama serve
```
If you get `bind: Only one usage of each socket address` (Windows) or `address already in use` (macOS, Linux), Ollama is already running.

### 3.2 Pull the model

```bash
ollama pull qwen2.5:1.5b
ollama list
```
`ollama list` should now show `qwen2.5:1.5b`. The download needs internet once. If you skip this step, section 1.3 of the notebook downloads the model and shows the progress.

### 3.3 Install uv and the Python packages

uv installs Python 3.12 and all packages for this project.

1. Install uv. Skip this step if `uv --version` already works.

   **Windows** (PowerShell)
   ```powershell
   powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```
   **macOS or Linux**
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```
   Then close and reopen the terminal.

2. Open a terminal inside the project folder and run:
   ```bash
   uv sync
   ```
   This creates the folder `.venv` with the package versions from `uv.lock`. The first time can take a few minutes, because PyTorch is large.

If you cannot use uv, create an environment with Python 3.12 and run `pip install -r requirements.txt`.

### 3.4 Run the notebook

1. Open `hands-on-rag.ipynb` in VS Code or Jupyter and select the kernel `.venv`.
2. Run the cells from top to bottom. Section 1.3 prints a test answer when both models are ready.

## 4. The documents

All documents are fictional and made for teaching. Bank Arunika is not a real bank.

| File | Content |
|---|---|
| `01_Home_Loan_Credit_Policy_2026.pdf` | The current home loan policy |
| `02_Home_Loan_Credit_Policy_2025.pdf` | The old policy, replaced in 2026 but still in the index |
| `03_Home_Loan_Promo_Flyer.pdf` | A marketing flyer for contract employees |
| `04_Applicant_File_Budi_Santoso.pdf` | The application file of Mr. Budi |
| `05_HR_Annual_Leave_Policy.pdf` | The annual leave policy, not about loans |

## 5. Troubleshooting

| Problem | What to do |
|---|---|
| `Ollama is installed but not running` | Open the Ollama app, or run `ollama serve` in a terminal and keep it open. Then run section 1.3 again. |
| `Ollama is not installed on this laptop` | Install Ollama (section 3.1), restart VS Code, then run section 1.3 again. |
| `ollama` is not recognized as a command | Close and reopen the terminal or VS Code after installing Ollama. |
| `Download failed`, or the download stops | Check the internet connection and run `ollama pull qwen2.5:1.5b` in a terminal. |
| `uv` is not recognized as a command | Close and reopen the terminal or VS Code after installing uv. |
| The kernel `.venv` does not appear in VS Code | Open the project folder itself in VS Code, check that `uv sync` finished, then reload VS Code. |
| `ModuleNotFoundError` | Run `uv sync`, then select the kernel `.venv`. |
| Answers are slow | Close other heavy programs. The first answer is slower because Ollama loads the model. |
| `Put the folder bank_arunika_docs next to this notebook` | Keep the notebook and the folder in the same place. |
| Your answers differ from another laptop's | Check that both use `qwen2.5:1.5b`. Small differences can still happen between laptops. |

## 6. References

1. Gao, Y., et al. (2023). Retrieval-augmented generation for large language models: A survey. arXiv:2312.10997.
2. Lewis, P., et al. (2020). Retrieval-augmented generation for knowledge-intensive NLP tasks. NeurIPS 33.
