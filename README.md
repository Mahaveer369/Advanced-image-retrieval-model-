# Advanced Image Retrieval Model (Multi-modal RAG)

## Overview
This project implements an Advanced Image Retrieval Model using a Multi-modal Retrieval-Augmented Generation (RAG) approach. It combines computer vision and natural language processing to retrieve and analyze content effectively.

## Features
- **Multi-modal Capabilities**: Leverages both text and vision models to understand and process data.
- **Interactive & Single Query Modes**: Supports both interactive sessions and single-shot queries for flexibility.
- **Enhanced Retrieval**: Utilizes advanced retrieval techniques to find precise content.
- **Text Summarization**: Includes functionality to summarize retrieved text for quick insights.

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
