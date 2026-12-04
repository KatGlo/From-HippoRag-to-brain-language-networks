# From HippoRAG to Brain Language Networks
This project explores the integration of the HippoRAG framework with neural language processing networks, drawing inspiration from the hippocampal indexing theory of human long-term memory. The goal is to enhance the retrieval capabilities of large language models (LLMs) by mimicking the brain's memory mechanisms.

## Overview

HippoRAG is a novel retrieval-augmented generation (RAG) framework that synergistically combines LLMs, knowledge graphs, and the Personalized PageRank algorithm. This integration aims to emulate the distinct roles of the neocortex and hippocampus in human memory, facilitating deeper and more efficient knowledge integration. ([arxiv.org](https://arxiv.org/abs/2405.14831))

In this project, we apply the HippoRAG framework to analyze brain language networks, seeking to understand how neurobiologically inspired models can improve language comprehension and processing.

## Key Components

- **Text Cleaning and Preparation**: Functions to clean and normalize text data, ensuring consistency and readability.
- **Knowledge Base Preparation**: Splitting documents into manageable chunks to create an efficient knowledge base for retrieval tasks.
- **Embedding and Indexing**: Utilizing the SentenceTransformer model to encode the knowledge base and employing FAISS for efficient similarity search.
- **Training Data Preparation**: Generating training data by pairing queries with relevant contexts and answers.
- **Context Retrieval**: Implementing functions to retrieve pertinent contexts based on input queries, enhancing the model's response accuracy.
- **Answer Generation**: Generating answers with the `meta-llama/Llama-Vision-Free` model through the Together API, with and without the retrieved context, to compare both setups.
- **Evaluation Metrics**: Calculating F1 Score, Precision, and Recall to assess the performance of the model's predictions.

## Project context and contributions

The pipeline in this repository (data preparation, embeddings and FAISS retrieval, evaluation and the HippoRAG experiments) was implemented by [Katarzyna Główczyk](https://github.com/KatGlo). Forked from the original repository set up by [BartekKruczek](https://github.com/BartekKruczek).

## Repository structure

- `hipporag_models.ipynb`: end-to-end pipeline (text cleaning, chunking, SentenceTransformers embeddings, FAISS index, context retrieval, answer generation with `meta-llama/Llama-Vision-Free` through the Together API with and without the retrieved context, evaluation)
- `file_preparation.py`: extracts text from a PDF into a .txt file used as the knowledge-base source (PyPDF2)

## How to run

The notebook was run on Kaggle (Python 3.10.14) with the knowledge-base text attached as a dataset.

1. Install the dependencies:
   ```bash
   pip install sentence-transformers faiss-cpu together numpy PyPDF2
   ```
2. Place the source PDF next to `file_preparation.py` as `2023_10_01_RS_ENG.pdf` (the AGH study regulations in English, not included in this repository) and run:
   ```bash
   python file_preparation.py
   ```
   The script saves the extracted text to `../regulamin_agh.txt`.
3. In `hipporag_models.ipynb`, change the path `../input/regulamin-agh/regulamin_agh.txt` (the Kaggle dataset location) to the location of the generated file.
4. Replace the `"api_key"` placeholder in `Together(api_key="api_key")` with your Together AI API key.
5. Run the cell that defines `queries` and `answers` before the knowledge-base cell, which uses them but is placed above it. Then run the last cell to generate the answers and print the evaluation.

## Results

Values copied from the saved output of `hipporag_models.ipynb`. Both setups answer the same 5 questions about the study regulations with `meta-llama/Llama-Vision-Free`. The answers are compared with the reference answers defined in the notebook using token-overlap F1, Precision and Recall, averaged over the questions.

| Setup | F1 Score | Precision | Recall |
|---|---|---|---|
| Vision-Free (question only, no context) | 0.13507957311364913 | 0.09369979690587549 | 0.24374536139242023 |
| HippoRAG (question with the context retrieved from the FAISS index) | 0.2642704126578538 | 0.19936552425986281 | 0.433127439009792 |

## References

- [HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models](https://arxiv.org/abs/2405.14831)
- [HippoRAG GitHub Repository](https://github.com/OSU-NLP-Group/HippoRAG)
- [The Margins of the Language Network in the Brain](https://www.frontiersin.org/articles/10.3389/fcomm.2020.519955/full)
- [Redefining Language Networks: Connectivity Beyond Localized Regions](https://www.frontiersin.org/articles/10.3389/fcomm.2020.519955/full)

