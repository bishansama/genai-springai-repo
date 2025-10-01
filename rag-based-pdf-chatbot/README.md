# Intelligent Q&A Chatbot for PDFs

## Overview
An intelligent chatbot application that allows users to upload PDF documents and ask context-aware questions about the content. The system provides accurate answers based on the uploaded document's information.

## Problem Solved
- **Document accessibility**: Makes information in large PDF documents easily searchable and accessible
- **Time efficiency**: Eliminates the need to manually search through lengthy documents
- **Context understanding**: Provides intelligent answers based on document context
- **Knowledge extraction**: Helps users quickly find specific information within documents

## Use Case
Users can upload research papers, manuals, reports, legal documents, or any PDF file and then ask specific questions about the content. The chatbot will analyze the document and provide relevant, context-aware answers.

## Solution Architecture
The application uses LangChain4j for PDF ingestion, document chunking, vector storage, and retrieval-augmented generation (RAG) to provide accurate, context-based responses to user queries.

## Learning Outcomes
By building this project, you will learn:
- **Document parsing and chunking**: Breaking down PDF content into manageable, searchable segments
- **Vector store basics**: Understanding ChromaDB/Redis/Weaviate for efficient document retrieval
- **RAG architecture**: Implementing Retrieval-Augmented Generation for context-aware responses
- **File upload handling**: Managing PDF file uploads and processing
- **Conversational AI**: Building interactive chat interfaces

## Technology Stack
- **Backend**: Spring Boot, LangChain4j
- **Frontend**: React, React Dropzone
- **AI Models**: Ollama/OpenAI
- **Vector Database**: ChromaDB
- **File Processing**: PDF parsing libraries
- **UI**: Modern chat interface components

## Features
- PDF file upload with drag-and-drop support
- Document processing and indexing
- Interactive chat interface
- Context-aware question answering
- Document chunking and vector storage
- Real-time response generation
- Chat history management

## Getting Started

### Prerequisites
- Java 17 or higher
- Node.js and npm
- ChromaDB setup
- OpenAI API key or Ollama installation
- Maven

### Installation
1. Clone the repository
2. Set up ChromaDB vector database
3. Configure AI model credentials
4. Install backend dependencies with Maven
5. Install frontend dependencies with npm
6. Run the Spring Boot application
7. Start the React development server

## API Endpoints
- `POST /api/upload` - Upload PDF documents
- `POST /api/chat` - Send questions and receive answers
- `GET /api/documents` - List uploaded documents
- `DELETE /api/documents/{id}` - Remove uploaded documents

## Architecture Components
- **PDF Parser**: Extracts text content from uploaded PDFs
- **Document Chunker**: Splits documents into searchable segments
- **Vector Store**: Stores document embeddings for efficient retrieval
- **RAG Engine**: Combines retrieval and generation for accurate answers
- **Chat Interface**: User-friendly conversational interface

## Contributing
Feel free to contribute to this project by submitting issues or pull requests.

## License
This project is open source and available under the MIT License.