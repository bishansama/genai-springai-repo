# Multilingual Customer Support Agent

## Overview
An intelligent AI agent that provides customer support in multiple languages, breaking down language barriers and ensuring consistent, accurate customer service across different linguistic communities.

## Problem Solved
- **Language barriers**: Enables support for customers in their native languages
- **24/7 availability**: Provides round-the-clock multilingual support
- **Consistency**: Ensures uniform service quality across all languages
- **Cost efficiency**: Reduces the need for multilingual human agents
- **Scalability**: Easily supports new languages and regions

## Use Case
Businesses with international customers can deploy this agent to handle support inquiries in multiple languages, providing accurate translations and culturally appropriate responses while maintaining access to their knowledge base.

## Solution Architecture
The system combines translation models with RAG (Retrieval-Augmented Generation) to detect languages, translate queries, retrieve relevant information, and provide accurate answers in the customer's preferred language.

## Learning Outcomes
By building this project, you will learn:
- **AI tool chaining**: Combining translation and answer generation capabilities
- **Dynamic prompt logic**: Adapting prompts based on detected languages and contexts
- **Language detection**: Implementing automatic language identification
- **Cross-lingual RAG**: Managing knowledge bases across multiple languages
- **Cultural adaptation**: Ensuring responses are culturally appropriate

## Technology Stack
- **Backend**: Spring Boot, LangChain4j
- **AI Models**: Ollama with Mistral or Mixtral for multilingual capabilities
- **Frontend**: React with internationalization support
- **Translation**: Integrated translation models
- **Knowledge Base**: Multilingual document storage and retrieval

## Features
- Automatic language detection
- Real-time translation capabilities
- Multilingual knowledge base search
- Cultural context awareness
- Support ticket management
- Conversation history in multiple languages
- Language preference settings
- Escalation to human agents
- Analytics and reporting by language
- Custom responses for different regions

## Supported Languages
- English
- Spanish
- French
- German
- Italian
- Portuguese
- Chinese (Simplified & Traditional)
- Japanese
- Korean
- Arabic
- Russian
- Dutch
- And more (easily extensible)

## Getting Started

### Prerequisites
- Java 17 or higher
- Node.js and npm
- Ollama with Mistral/Mixtral models
- Maven
- Database for conversation storage

### Installation
1. Clone the repository
2. Install Ollama and download multilingual models
3. Set up the database
4. Configure supported languages
5. Install backend dependencies with Maven
6. Install frontend dependencies with npm
7. Configure application properties
8. Run the Spring Boot application
9. Start the React development server

## API Endpoints
- `POST /api/support/chat` - Send multilingual support messages
- `GET /api/support/detect-language` - Detect message language
- `POST /api/support/translate` - Translate text between languages
- `GET /api/support/history` - Get conversation history
- `POST /api/support/escalate` - Escalate to human agent
- `GET /api/support/languages` - Get supported languages

## Key Components
- **Language Detector**: Identifies the language of incoming messages
- **Translation Engine**: Handles bidirectional translation
- **Knowledge Retriever**: Searches multilingual knowledge base
- **Response Generator**: Creates culturally appropriate responses
- **Context Manager**: Maintains conversation context across languages

## Workflow
1. **Language Detection**: Automatically identify customer's language
2. **Query Translation**: Translate to base language for processing
3. **Knowledge Retrieval**: Search relevant information
4. **Response Generation**: Create appropriate answer
5. **Response Translation**: Translate back to customer's language
6. **Cultural Adaptation**: Ensure cultural appropriateness

## Advanced Features
- Regional dialect support
- Cultural context adaptation
- Sentiment analysis across languages
- Multilingual analytics dashboard
- Language-specific escalation rules
- Time zone aware responses

## Configuration
- Language model selection
- Translation quality settings
- Cultural adaptation rules
- Escalation criteria
- Response templates by language

## Contributing
Feel free to contribute to this project by submitting issues or pull requests.

## License
This project is open source and available under the MIT License.