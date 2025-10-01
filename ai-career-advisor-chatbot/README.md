# Personalized Career Advisor Chatbot

## Overview
An intelligent chatbot designed to help students and professionals navigate their career paths by providing personalized advice, guidance, and recommendations based on individual skills, interests, and market trends.

## Problem Solved
- **Lack of personalized career guidance**: Provides tailored advice based on individual profiles
- **Outdated career information**: Offers current market insights and trends
- **Accessibility to career counseling**: Makes professional career advice available 24/7
- **Decision paralysis**: Helps users make informed career decisions through structured guidance

## Use Case
Students exploring career options, professionals considering career changes, or individuals seeking advancement opportunities can interact with the chatbot to receive personalized career advice, skill recommendations, and pathway suggestions.

## Solution Architecture
The application uses an AI agent with context memory and guided prompts to maintain conversational flow and provide consistent, personalized advice throughout multi-turn conversations.

## Learning Outcomes
By building this project, you will learn:
- **Multi-turn chat flows**: Managing complex conversational interactions with memory
- **Memory and persona setup**: Implementing context retention across chat sessions
- **Prompt chaining**: Creating sophisticated prompt sequences for guided conversations
- **AI agent architecture**: Building intelligent agents with persistent context
- **Conversational UI design**: Creating engaging chat interfaces

## Technology Stack
- **Backend**: Spring Boot, LangChain4j
- **Frontend**: React Chat UI components
- **AI Models**: Ollama (local deployment)
- **Memory**: Context management for conversation history
- **Database**: Session and user profile storage

## Features
- Personalized career assessments
- Multi-turn conversational flow
- Context-aware recommendations
- Skill gap analysis
- Industry trend insights
- Career pathway mapping
- Resume and profile optimization tips
- Interview preparation guidance
- Salary and market information

## Getting Started

### Prerequisites
- Java 17 or higher
- Node.js and npm
- Ollama installation and setup
- Maven
- Database (PostgreSQL/MySQL recommended)

### Installation
1. Clone the repository
2. Install and configure Ollama
3. Set up the database
4. Install backend dependencies with Maven
5. Install frontend dependencies with npm
6. Configure application properties
7. Run the Spring Boot application
8. Start the React development server

## API Endpoints
- `POST /api/chat` - Send messages to the career advisor
- `GET /api/chat/history` - Retrieve conversation history
- `POST /api/profile` - Update user profile information
- `GET /api/recommendations` - Get personalized career recommendations
- `POST /api/assessment` - Submit career assessment responses

## Key Components
- **Conversation Manager**: Handles multi-turn chat flows
- **Memory System**: Maintains context across sessions
- **Persona Engine**: Adapts responses based on user profile
- **Recommendation Engine**: Generates personalized career advice
- **Assessment Module**: Evaluates skills and interests

## Chat Flow Examples
1. **Initial Assessment**: Skills, interests, experience level
2. **Career Exploration**: Industry options, role descriptions
3. **Skill Development**: Learning recommendations, courses
4. **Action Planning**: Next steps, timeline, resources

## Contributing
Feel free to contribute to this project by submitting issues or pull requests.

## License
This project is open source and available under the MIT License.