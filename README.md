# **AI PDF Reader Chatbot**

An AI-powered PDF reader chatbot built with **RAG (Retrieval-Augmented Generation)** that lets you upload PDF documents and ask questions in natural language for instant, context-aware answers powered by Google Gemini.

---

## **Requirements**

- **Python** 3.9 or higher (or **Google Colab**)
- **Google Gemini API Key**
- **Dependencies:**
  ```text
How It Works
Upload & Parse: Loads the uploaded PDF using PyPDFLoader.

Chunking: Splits text into overlapping chunks (chunk_size=500, chunk_overlap=50) with RecursiveCharacterTextSplitter.

Embed & Index: Converts chunks into vectors using sentence-transformers/all-Minilm-L6-v2 and stores them in FAISS.

Retrieve & Generate: Finds the top 3 relevant chunks (k=3) and uses Gemini (gemini-2.5-flash-lite) to answer strictly from the document context.
  langchain-community
  langchain-text-splitters
  sentence-transformers
  faiss-cpu
  pypdf
  google-genai
  gradio
  Installation & Usage
Clone the repository

Bash
git clone [https://github.com/hrjagadeep-code/AI-PDF-READER-CHATBOT.git](https://github.com/hrjagadeep-code/AI-PDF-READER-CHATBOT.git)
cd AI-PDF-READER-CHATBOT
Install the required packages

Bash
pip install langchain langchain-community langchain-text-splitters sentence-transformers faiss-cpu pypdf google-genai gradio
Run in Google Colab / Jupyter

Open the .ipynb notebook file.

Run the cells in order.

When prompted, enter your Google Gemini API Key.

Use the PDF Intelligence Portal (Gradio UI) to upload a PDF and click Execute Query.

UI Options Included
Modern Gradio UI (PDF Intelligence Portal): Styled gr.Blocks dashboard with a custom dark answer panel and public share link.

Custom HTML/CSS Dashboard: Native Colab widget interface connected to Python via google.colab.output.

Basic Gradio Interface: Minimal gr.Interface prototype
  
