# SmartRAG AI – Document Intelligence Workflow

An AI-powered Retrieval-Augmented Generation (RAG) workflow built using n8n, OpenAI, Google Drive, and Pinecone to automatically process documents and provide intelligent conversational responses.

## Workflow Preview

### Document Ingestion Workflow

![RAG Insert](RAG_Insertion.png)

### AI Retrieval Workflow

![RAG Retrieval](RAG_Retrieval.png)

## Project Overview

This project automatically monitors Google Drive for newly uploaded files, downloads documents, converts them into embeddings using OpenAI, and stores them in Pinecone Vector Database.

When a user sends a query, the AI Agent retrieves relevant information from the vector database and generates contextual responses.

The objective of this project is to create an intelligent knowledge assistant that can understand and answer questions from uploaded documents.

## Features

- Automatic Google Drive file monitoring
- Document ingestion automation
- OpenAI embedding generation
- Pinecone vector storage
- AI-powered document retrieval
- Conversational question answering
- Real-time document processing
- RAG-based architecture

## Workflow Architecture

### Document Processing Flow

Google Drive Trigger  
↓  
File Download  
↓  
Document Loader  
↓  
OpenAI Embeddings  
↓  
Pinecone Vector Storage

### Retrieval Flow

User Query  
↓  
AI Agent  
↓  
Pinecone Vector Search  
↓  
Relevant Context Retrieval  
↓  
OpenAI Response Generation

## Components Used

### Data Processing Layer
- Google Drive Trigger
- File Download
- Document Loader

### AI Layer
- OpenAI Chat Model
- OpenAI Embeddings
- AI Agent

### Storage Layer
- Pinecone Vector Database

## Tech Stack

- n8n
- OpenAI API
- Pinecone
- Google Drive API
- Vector Database
- Retrieval Augmented Generation (RAG)

## Project Structure

├── RAG_Insertion.png  
├── RAG_Retrieval.png  
├── workflow.json  
├── README.md  

## Example Use Cases

- Internal knowledge assistant
- Document search automation
- FAQ assistant
- Enterprise knowledge base
- AI-powered support system

## Business Impact

- Reduces manual document searching
- Improves information retrieval speed
- Supports scalable AI knowledge systems
- Enables intelligent document interaction

## Future Enhancements

- Multi-file support
- Multi-language capability
- Advanced search filtering
- Analytics dashboard