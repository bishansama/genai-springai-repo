# AI-Powered Text Summarizer Web App

## Overview
A web application that allows users to paste long text and receive concise, AI-generated summaries. This project helps users save time by quickly extracting key information from lengthy content.

## Problem Solved
- **Time-saving**: Reduces the time needed to read and understand lengthy documents
- **Information extraction**: Quickly identifies key points from large amounts of text
- **Accessibility**: Makes complex content more digestible

## Use Case
Users can paste articles, research papers, reports, or any long-form text into the application and receive a well-structured summary that captures the essential information.

## Solution Architecture
The application leverages Spring AI and Ollama/OpenAI to summarize text using advanced prompt chaining techniques, ensuring high-quality and contextually relevant summaries.

## Learning Outcomes
By building this project, you will learn:
- **Basic Spring AI setup**: Understanding the fundamentals of integrating AI capabilities into Spring applications
- **REST API development**: Creating endpoints for summary generation and text processing
- **Frontend integration**: Building a simple React frontend with modern UI components
- **AI prompt engineering**: Crafting effective prompts for text summarization

## Technology Stack
- **Backend**: Spring Boot, Spring AI
- **Frontend**: React, Tailwind CSS
- **AI Models**: OpenAI GPT or Ollama (e.g., Mistral)
- **API**: RESTful services for text processing

## Features
- Clean and intuitive user interface
- Real-time text summarization
- Support for various text lengths
- Responsive design with Tailwind CSS
- Error handling and validation

## Getting Started

### Prerequisites
- Java 17 or higher
- Node.js and npm
- OpenAI API key or Ollama setup
- Maven

### Installation
1. Clone the repository
2. Configure your AI model credentials
3. Install backend dependencies with Maven
4. Install frontend dependencies with npm
5. Run the Spring Boot application
6. Start the React development server

## API Endpoints
- `POST /api/summarize` - Submit text for summarization
- `GET /api/health` - Health check endpoint

## Contributing
Feel free to contribute to this project by submitting issues or pull requests.

## License
This project is open source and available under the MIT License.