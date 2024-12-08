# Data Pipeline Overview

## Overview

The data pipeline in RAGit is designed to facilitate the seamless flow of data
from raw documents to actionable information in a Retrieval Augmented
Generation (RAG) solution. This page provides a high-level overview of each
stage in the pipeline, highlighting the key processes involved.

## Stages of the Data Pipeline

### Document Collection

The backend process begins by gathering all supported documents (PDF, DOCX, and
Markdown) from a designated directory. These documents serve as the foundation
for RAG creation.

### Document Splitting and Database Insertion

Once the documents are collected, they are divided into smaller chunks for
easier processing and searchability. Each document is split into chunks based
on defined criteria (e.g., paragraph breaks, sentence boundaries).

- **Database Insertion**: These chunks are then stored in a relational
  database. This process is incremental, allowing the database to be updated
  without requiring all documents upfront.

- **Splitting pdf files**

Pdf files are firstly been converted to images (one image per page) and then
each images is converted to a markdown. Once the markdown is created then all
the rest of the process (finding embeddings and storing to the vector database)
are following the same exact process as any other markdown.


### Embedding Calculation and Insertion

To enable vector-based search, embeddings are computed for each chunk stored in
the database. Embeddings are numerical representations of the text that capture
its semantic meaning.

- **Embedding Calculation**: A dedicated process identifies chunks in the
  database that lack embeddings.

- **Embedding Insertion**: These embeddings are then calculated and stored back
  into the database.

### Vector Database Construction

The vector database is constructed or updated using the embeddings stored in
the relational database. This step allows for the efficient retrieval of
relevant chunks based on semantic similarity.

- **Vector Database Update**: Embeddings are indexed in the vector database,
  enabling search operations that return chunks similar to a given query.

### Front End Deployment

The vector database and web service frontend are deployed to a web server,
making the RAG solution accessible to users.

- **Web Service**: The web service interacts with the vector database to
  retrieve relevant chunks in response to user queries.

### Evaluation and Improvements

User interactions with the frontend are monitored to collect feedback and
evaluate the performance of the RAG solution. This feedback loop informs
periodic updates and improvements to the data pipeline.

- **User Feedback**: Collects user evaluations (e.g., thumbs up or down) to
  assess the quality of the responses.

- **Periodic Updates**: Utilizes feedback to periodically update the vector
  database, refine prompts, and improve other components affecting the
  solution's quality.

## High-Level Data Pipeline Workflow

1. **Document Collection**
   - Gather supported documents (PDF, DOCX, Markdown).

2. **Document Splitting and Database Insertion**
   - Split documents into chunks.
   - Insert chunks into the relational database.

3. **Embedding Calculation and Insertion**
   - Identify chunks without embeddings.
   - Calculate and insert embeddings into the database.

4. **Vector Database Construction**
   - Index embeddings in the vector database.

5. **Front End Deployment**
   - Deploy the vector database and web service frontend to a web server.

6. **Evaluation and Improvements**
   - Collect user feedback to evaluate performance.
   - Periodically update and improve the data pipeline.

## Summary

The data pipeline in RAGit is a comprehensive and iterative process that
transforms raw documents into a usable and efficient RAG solution. By following
these stages, RAGit ensures that data is accurately processed, indexed, and
made accessible for retrieval augmented generation tasks, enabling robust and
effective applications.
