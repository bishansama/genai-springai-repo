# Enterprise RAG Agent with Admin Console

## Overview
A comprehensive enterprise-grade Retrieval-Augmented Generation (RAG) system that enables organizations to ingest, manage, and query their internal knowledge base with role-based access controls and administrative oversight.

## Problem Solved
- **Information silos**: Centralizes enterprise knowledge across departments
- **Access control complexity**: Implements role-based permissions for sensitive information
- **Knowledge discovery**: Makes organizational knowledge easily searchable and accessible
- **Compliance requirements**: Provides audit trails and access logging
- **Scalability challenges**: Handles large-scale enterprise document repositories
- **Integration barriers**: Connects disparate data sources into unified knowledge base

## Use Case
Enterprise organizations can ingest documents, databases, and various data sources into a centralized knowledge base, allowing employees to query information based on their roles and permissions while providing administrators with comprehensive management and monitoring capabilities.

## Solution Architecture
The system combines advanced RAG architecture with enterprise-grade security, featuring document ingestion pipelines, vector storage, role-based access controls, query auditing, and comprehensive administrative interfaces for managing users, content, and system performance.

## Learning Outcomes
By building this project, you will learn:
- **Full-stack architecture**: Complete enterprise application development
- **Authentication with Keycloak**: Enterprise identity and access management
- **Query auditing and admin controls**: Compliance and monitoring systems
- **Vector database management**: Large-scale similarity search implementation
- **Role-based security**: Fine-grained access control systems
- **Enterprise integration patterns**: Connecting multiple data sources
- **Scalable RAG architecture**: High-performance retrieval systems

## Technology Stack
- **Backend**: Spring Boot, Spring Security, LangChain4j
- **Frontend**: React with admin dashboard components
- **Vector Database**: Redis with vector search or Weaviate
- **AI Models**: Ollama with enterprise-grade models
- **Authentication**: Keycloak for identity management
- **Database**: PostgreSQL for metadata and audit logs
- **Message Queue**: Redis for async processing
- **Monitoring**: Prometheus and Grafana integration

## Features
- Multi-source document ingestion (PDFs, Word, Excel, databases, APIs)
- Role-based access control with fine-grained permissions
- Advanced search with semantic similarity and keyword matching
- Real-time query processing with caching
- Comprehensive audit logging and compliance reporting
- Administrative dashboard for user and content management
- Analytics and usage insights
- API rate limiting and quota management
- Multi-tenant architecture support
- Automated content classification and tagging

## Getting Started

### Prerequisites
- Java 17 or higher
- Node.js and npm
- Docker and Docker Compose
- Keycloak server
- Redis with vector search capabilities
- PostgreSQL database
- Ollama with enterprise models
- Maven

### Installation
1. Clone the repository
2. Set up Keycloak server and configure realms
3. Configure Redis with vector search module
4. Set up PostgreSQL database
5. Install and configure Ollama with required models
6. Configure application properties for all services
7. Run Docker Compose for infrastructure services
8. Build and run the Spring Boot application
9. Install and start the React admin console
10. Configure initial admin users and roles

## API Endpoints

### Document Management
- `POST /api/documents/upload` - Upload documents for ingestion
- `GET /api/documents` - List documents with pagination
- `DELETE /api/documents/{id}` - Remove document from knowledge base
- `PUT /api/documents/{id}/permissions` - Update document access permissions

### Query Interface
- `POST /api/query` - Submit knowledge base queries
- `GET /api/query/history` - Get user query history
- `POST /api/query/feedback` - Submit query result feedback

### Administration
- `GET /api/admin/users` - Manage user accounts and roles
- `GET /api/admin/analytics` - System usage and performance metrics
- `GET /api/admin/audit` - Access audit logs and compliance reports
- `POST /api/admin/roles` - Create and manage custom roles
- `GET /api/admin/system/health` - System health and status monitoring

## Role-Based Access Control

### User Roles
- **Super Admin**: Full system access and configuration
- **Department Admin**: Manage users and content within department
- **Content Manager**: Upload and manage documents
- **Analyst**: Advanced query capabilities with analytics access
- **Standard User**: Basic query and search functionality
- **Guest**: Limited read-only access to public content

### Permission Levels
- **Document Level**: Control access to specific documents
- **Category Level**: Manage access by content categories
- **Department Level**: Restrict access by organizational units
- **Sensitivity Level**: Control based on information classification

## Key Components

### Ingestion Pipeline
- **Document Parser**: Extracts text from various file formats
- **Content Classifier**: Automatically categorizes and tags content
- **Chunk Processor**: Optimizes content for vector storage
- **Metadata Extractor**: Captures document properties and relationships

### Query Engine
- **Semantic Search**: Vector-based similarity matching
- **Hybrid Search**: Combines semantic and keyword search
- **Context Builder**: Assembles relevant information for AI processing
- **Response Generator**: Creates comprehensive answers using RAG

### Security Layer
- **Authentication Service**: Integrates with Keycloak for SSO
- **Authorization Engine**: Enforces role-based access controls
- **Audit Logger**: Records all system interactions
- **Data Encryption**: Protects sensitive information at rest and in transit

### Admin Console
- **User Management**: Create, modify, and deactivate user accounts
- **Content Dashboard**: Monitor document ingestion and processing
- **Analytics Panel**: Track usage patterns and system performance
- **Audit Interface**: Review access logs and compliance reports

## Enterprise Features

### Multi-Tenant Support
- Isolated data spaces for different organizations
- Tenant-specific configuration and branding
- Resource allocation and usage monitoring
- Cross-tenant security enforcement

### Integration Capabilities
- **Database Connectors**: Direct integration with enterprise databases
- **API Integrations**: Connect to external systems and services
- **File System Monitoring**: Automatic ingestion from network drives
- **Email Integration**: Process and index email communications

### Compliance and Governance
- **Data Retention Policies**: Automated content lifecycle management
- **Privacy Controls**: GDPR and data protection compliance
- **Audit Trails**: Comprehensive logging for regulatory requirements
- **Data Classification**: Automatic sensitivity labeling and handling

### Performance and Scalability
- **Horizontal Scaling**: Multi-instance deployment support
- **Caching Strategies**: Multi-level caching for optimal performance
- **Load Balancing**: Distribute queries across multiple instances
- **Resource Monitoring**: Real-time performance metrics and alerting

## Analytics and Insights
- User engagement and query patterns
- Content popularity and usage statistics
- System performance and response times
- Security events and access violations
- Resource utilization and capacity planning
- ROI metrics and knowledge base effectiveness

## Configuration Management
- Environment-specific configuration profiles
- Feature flags for gradual rollouts
- Dynamic configuration updates without restarts
- Configuration validation and testing tools
- Backup and restore capabilities

## Monitoring and Alerting
- Real-time system health monitoring
- Performance metrics and SLA tracking
- Security event detection and alerting
- Capacity planning and resource optimization
- Integration with enterprise monitoring tools

## Contributing
This enterprise solution welcomes contributions from developers familiar with large-scale systems, security, and enterprise architecture patterns.

## License
This project is available under the Enterprise License with commercial usage terms.