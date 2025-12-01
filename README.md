# Advanced Image Retrieval Model (Multi-modal RAG)

## Overview
This project implements an Advanced Image Retrieval Model using a Multi-modal Retrieval-Augmented Generation (RAG) approach. It combines computer vision and natural language processing to retrieve and analyze content effectively.

## Features
- **Multi-modal Capabilities**: Leverages both text and vision models to understand and process data.
- **Interactive & Single Query Modes**: Supports both interactive sessions and single-shot queries for flexibility.
- **Enhanced Retrieval**: Utilizes advanced retrieval techniques to find precise content.
- **Text Summarization**: Includes functionality to summarize retrieved text for quick insights.

## System Architecture
The system employs a sophisticated Multi-modal RAG architecture designed for high-precision retrieval and analysis:

1.  **Data Ingestion**:
    - **PDF Processing**: Extracts text and images from documents using `PyMuPDF`.
    - **OCR**: Applies `PyTesseract` to extract text from embedded images, charts, and diagrams.

2.  **Embedding Generation**:
    - **Text Embeddings**: Uses `all-mpnet-base-v2` (Sentence Transformers) to create semantic vector representations of text chunks.
    - **Visual Embeddings**: Uses `openai/clip-vit-base-patch32` (CLIP) to project images into a shared semantic space with text.

3.  **Retrieval System (Dual-Path)**:
    - **Hybrid Search**: Performs simultaneous retrieval using both text-to-text (semantic similarity) and text-to-image (CLIP similarity) matching.
    - **Query Expansion**: Automatically expands queries with domain-specific terminology to improve recall.

4.  **Re-Ranking & Fusion**:
    - **Multi-Signal Re-Ranking**: Fuses scores from text similarity, visual similarity, and structural context (e.g., page layout, presence of OCR text).
    - **Context-Aware Scoring**: Prioritizes results that are contextually relevant to the query type (Visual vs. Textual).

5.  **Generation & Response**:
    - **Vision Analysis**: Utilizes **Azure's Llama-3.2-90B-Vision-Instruct** model to generate detailed descriptions and answers based on retrieved images.
    - **Text Summarization**: Uses the Llama-3.2-90B model to synthesize answers from retrieved text passages.

## Tech Stack
### Core & Processing
- **Python**: Primary programming language.
- **PyMuPDF**: High-performance PDF parsing and extraction.
- **PyTesseract**: Optical Character Recognition (OCR) for image text extraction.
- **Pillow (PIL)**: Image processing and manipulation.

### Machine Learning & AI
- **PyTorch**: Deep learning framework.
- **Transformers (Hugging Face)**: Model loading and inference.
- **Sentence Transformers**: For generating state-of-the-art text embeddings (`all-mpnet-base-v2`).
- **CLIP (OpenAI)**: For connecting text and images (`clip-vit-base-patch32`).
- **FAISS**: Efficient similarity search and clustering of dense vectors.

### Cloud & APIs
- **Azure Vision API**: Powered by **Llama-3.2-90B-Vision-Instruct** for advanced visual understanding and reasoning.

### Utilities
- **NumPy**: Numerical computing.
- **Matplotlib**: Visualization and image display.
- **Requests**: HTTP requests for API interaction.

## Workflow
The core logic is encapsulated in `app.ipynb`. The workflow generally involves:
1.  **Metadata Loading**: Loading metadata for the image/text dataset.
2.  **Query Processing**: Accepting user queries (text or image-related).
3.  **Retrieval**: Searching the dataset using vector embeddings or other retrieval methods.
4.  **Generation/Response**: Using a Large Language Model (LLM) and/or Vision Model to generate a response based on the retrieved context.

## Usage
To run the application:

1.  Ensure you have the necessary dependencies installed (e.g., Python, Jupyter Notebook, and required libraries).
2.  Open `app.ipynb` in Jupyter Notebook or JupyterLab.
3.  Run the cells to initialize the models and functions.
4.  Execute the main loop or query function as demonstrated in the notebook.

```python
# Example usage from the notebook
# Interactive mode
run_query_loop(metadata_file, use_vision_model=True, use_text_summarization=True, use_enhanced_retrieval=True)

# Single query mode
find_precise_content(
    query="Your query here",
    metadata_file=metadata_file,
    use_vision_model=True,
    use_text_summarization=True,
    use_enhanced_retrieval=True
)
```

## Repository
[https://github.com/Mahaveer369/Advanced-image-retrieval-model-](https://github.com/Mahaveer369/Advanced-image-retrieval-model-)
