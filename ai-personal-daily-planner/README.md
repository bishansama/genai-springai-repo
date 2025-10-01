# Personal Productivity Agent

## Overview
An intelligent AI agent that helps users plan their daily schedules, prioritize tasks, and optimize productivity by analyzing personal preferences, deadlines, and workload patterns to create personalized daily plans.

## Problem Solved
- **Task overwhelm**: Helps users prioritize and organize multiple tasks effectively
- **Poor time management**: Optimizes schedule allocation based on task importance and deadlines
- **Lack of structure**: Provides organized daily plans and routines
- **Productivity inefficiency**: Identifies optimal work patterns and suggests improvements
- **Decision fatigue**: Automates daily planning decisions

## Use Case
Busy professionals, students, and individuals seeking better work-life balance can use this agent to automatically generate optimized daily schedules, receive task prioritization recommendations, and track productivity patterns.

## Solution Architecture
The system uses LangChain4j tools to manage task lists, integrate with calendar systems, and create time-aware prompts that consider user preferences, deadlines, and productivity patterns.

## Learning Outcomes
By building this project, you will learn:
- **AI planning agent**: Implementing intelligent scheduling and task management
- **API integrations**: Connecting with calendar services and productivity tools
- **Time-aware prompts**: Creating context-sensitive AI responses based on time and deadlines
- **Preference learning**: Adapting recommendations based on user behavior patterns
- **Workflow automation**: Streamlining personal productivity processes

## Technology Stack
- **Backend**: Spring Boot, LangChain4j
- **AI Models**: Ollama for intelligent planning and recommendations
- **Frontend**: React with calendar and task management interfaces
- **Cache/Storage**: Redis for session data and preferences
- **Integrations**: Calendar APIs (Google Calendar, Outlook)
- **Notifications**: Real-time updates and reminders

## Features
- Intelligent daily schedule generation
- Task prioritization based on deadlines and importance
- Calendar integration and synchronization
- Productivity pattern analysis
- Personalized recommendations
- Goal tracking and progress monitoring
- Time blocking and focus session planning
- Habit tracking and formation
- Meeting preparation and follow-up suggestions
- Work-life balance optimization

## Getting Started

### Prerequisites
- Java 17 or higher
- Node.js and npm
- Redis server
- Ollama installation
- Maven
- Calendar API credentials (Google/Outlook)

### Installation
1. Clone the repository
2. Set up Redis server
3. Install and configure Ollama
4. Configure calendar API credentials
5. Install backend dependencies with Maven
6. Install frontend dependencies with npm
7. Configure application properties
8. Run the Spring Boot application
9. Start the React development server

## API Endpoints
- `POST /api/planner/schedule` - Generate daily schedule
- `GET /api/planner/tasks` - Get task list with priorities
- `POST /api/planner/task` - Add new task
- `PUT /api/planner/task/{id}` - Update task status
- `GET /api/planner/analytics` - Get productivity analytics
- `POST /api/planner/preferences` - Update user preferences
- `GET /api/calendar/events` - Sync calendar events

## Key Components
- **Schedule Generator**: Creates optimized daily plans
- **Task Prioritizer**: Ranks tasks by importance and urgency
- **Calendar Integrator**: Syncs with external calendar services
- **Pattern Analyzer**: Identifies productivity trends and patterns
- **Preference Engine**: Learns and adapts to user preferences
- **Notification Manager**: Sends timely reminders and updates

## Planning Algorithm
1. **Task Analysis**: Evaluate deadlines, importance, and estimated time
2. **Calendar Review**: Check existing appointments and commitments
3. **Preference Application**: Apply user's working hours and preferences
4. **Optimization**: Create balanced schedule with breaks and buffer time
5. **Adaptation**: Adjust based on historical productivity patterns

## Productivity Features
- **Time Blocking**: Allocate focused time for important tasks
- **Energy Management**: Schedule demanding tasks during peak energy hours
- **Break Optimization**: Suggest optimal break timing and duration
- **Distraction Management**: Identify and minimize productivity blockers
- **Goal Alignment**: Ensure daily tasks support long-term objectives

## Analytics and Insights
- Daily productivity scores
- Task completion rates
- Time allocation analysis
- Energy level patterns
- Goal progress tracking
- Habit formation metrics

## Integration Capabilities
- Google Calendar synchronization
- Microsoft Outlook integration
- Task management tools (Todoist, Asana)
- Note-taking apps (Notion, Evernote)
- Time tracking applications
- Habit tracking apps

## Personalization Features
- Learning user preferences over time
- Adapting to productivity patterns
- Customizable planning templates
- Flexible scheduling rules
- Personal goal integration

## Contributing
Feel free to contribute to this project by submitting issues or pull requests.

## License
This project is open source and available under the MIT License.