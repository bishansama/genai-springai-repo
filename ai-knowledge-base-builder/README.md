# Generative Knowledge Base Builder

## Overview
An intelligent system that automatically generates structured knowledge bases, FAQs, and searchable documentation from unstructured content such as emails, meeting notes, documents, and other organizational data.

## Problem Solved
- **Information silos**: Consolidates scattered knowledge into a centralized, searchable system
- **Manual documentation**: Automates the creation of structured knowledge from unstructured sources
- **Knowledge loss**: Prevents organizational knowledge from being lost or forgotten
- **Search inefficiency**: Makes information easily discoverable and accessible
- **Maintenance overhead**: Reduces the effort required to keep knowledge bases current

## Use Case
Organizations can feed various types of unstructured content (emails, meeting transcripts, documents, support tickets) into the system to automatically generate organized, searchable knowledge bases and FAQ sections.

## Solution Architecture
The system uses extraction chains to identify patterns, extract key information, and structure content for database storage, creating a comprehensive and searchable knowledge repository.

## Learning Outcomes
By building this project, you will learn:
- **Data transformation using LLMs**: Converting unstructured text into structured information
- **Normalization for database storage**: Organizing extracted data for efficient storage and retrieval
- **Pattern recognition**: Identifying common themes and topics in large datasets
- **Information extraction**: Pulling relevant details from various content types
- **Knowledge graph creation**: Building relationships between different pieces of information

## Technology Stack
- **Backend**: Spring Boot, LangChain4j
- **AI Models**: Ollama for content analysis and extraction
- **Frontend**: React with search and management interfaces
- **Database**: PostgreSQL for structured knowledge storage
- **Search**: Full-text search capabilities
- **Processing**: Batch processing for large content volumes

## Features
- Multi-format content ingestion (emails, PDFs, text files, meeting notes)
- Automatic topic categorization
- FAQ generation from common questions
- Knowledge article creation
- Duplicate content detection and merging
- Search and filtering capabilities
- Content versioning and updates
- Analytics and usage tracking
- Export functionality
- Admin dashboard for content management

## Getting Started

### Prerequisites
- Java 17 or higher
- Node.js and npm
- PostgreSQL database
- Ollama installation
- Maven

### Installation
1. Clone the repository
2. Set up PostgreSQL database
3. Install and configure Ollama
4. Install backend dependencies with Maven
5. Install frontend dependencies with npm
6. Configure database connection
7. Run database migrations
8. Start the Spring Boot application
9. Launch the React development server

## API Endpoints
- `POST /api/content/ingest` - Upload content for processing
- `GET /api/knowledge/search` - Search knowledge base
- `GET /api/knowledge/categories` - Get content categories
- `POST /api/knowledge/articles` - Create/update knowledge articles
- `GET /api/analytics/usage` - Get usage analytics
- `DELETE /api/content/{id}` - Remove content from knowledge base

## Content Processing Pipeline
1. **Ingestion**: Accept various content formats
2. **Preprocessing**: Clean and normalize text content
3. **Extraction**: Identify key information and topics
4. **Categorization**: Organize content into relevant categories
5. **Deduplication**: Merge similar or duplicate content
6. **Structuring**: Format information for database storage
7. **Indexing**: Create searchable indexes for fast retrieval

## Key Components
- **Content Parser**: Handles multiple file formats and data sources
- **Information Extractor**: Uses AI to identify key information
- **Topic Classifier**: Automatically categorizes content
- **Duplicate Detector**: Identifies and merges similar content
- **Search Engine**: Provides fast, relevant search results
- **Analytics Engine**: Tracks usage and content performance

## Supported Content Types
- Email conversations and threads
- Meeting notes and transcripts
- PDF documents and reports
- Word documents and presentations
- Support tickets and conversations
- Wiki pages and documentation
- Chat logs and discussions

## Knowledge Base Features
- Hierarchical categorization
- Tag-based organization
- Full-text search with relevance scoring
- Related content suggestions
- Content freshness indicators
- User feedback and ratings
- Access control and permissions

## Analytics and Insights
- Content usage statistics
- Search query analysis
- Knowledge gap identification
- Content performance metrics
- User engagement tracking

## Contributing
Feel free to contribute to this project by submitting issues or pull requests.

## License
This project is open source and available under the MIT License.