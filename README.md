# Semantic search for C++ notes

Ask a question in plain English and read the three closest passages from [the included C++ notes](C++_Introduction.txt). The Streamlit interface shows the source text directly. This demo implements the retrieval stage of a RAG application and does not generate answers.

## Try it locally

Use Python 3.11 and Git. Run these commands from a terminal.

```bash
git clone https://github.com/jagrutkewate54-dev/ChatbotDemo.git
cd ChatbotDemo
python -m venv .venv
```

Activate the environment with `.venv\Scripts\Activate.ps1` in PowerShell or `source .venv/bin/activate` on Linux or macOS. Stay in the project directory so the app can find the notes.

```bash
python -m pip install -r requirements.txt
python -m streamlit run chatbotDemo.py
```

Open the local URL printed by Streamlit. The first launch downloads the embedding model and builds the index. No paid API key is required.

## Example search

Enter **How does C++ handle memory?** and press Enter. Compare the three passages under **Retrieved Context**. Try rephrasing the query and see how their order changes.

## Inside the search

1. [The app](chatbotDemo.py) reads the UTF-8 document and splits it into chunks of up to 200 characters with a target overlap of 20.
2. The Hugging Face model `all-MiniLM-L6-v2` encodes the chunks as vectors. FAISS indexes them in memory.
3. Streamlit caches the index across reruns. Each query returns the three nearest matches, even when the question is unrelated to C++.

Short passages can cut off a definition. Check the original notes for context. Restart Streamlit after editing the notes to rebuild the cached index.
