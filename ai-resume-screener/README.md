# AI Resume Screener for Recruiters

## Overview
An intelligent resume screening application that helps recruiters automatically evaluate and match candidate resumes against job descriptions, significantly reducing the time spent on initial candidate screening.

## Problem Solved
- **Time-consuming manual screening**: Automates the initial resume review process
- **Inconsistent evaluation criteria**: Provides standardized scoring across all candidates
- **High volume processing**: Handles large numbers of applications efficiently
- **Bias reduction**: Focuses on skills and qualifications rather than subjective factors
- **Missed qualified candidates**: Ensures comprehensive evaluation of all applications

## Use Case
Recruiters and HR professionals can upload job descriptions and candidate resumes to receive automated matching scores, key insights, and recommendations for which candidates to interview first.

## Solution Architecture
The application compares resume content with job descriptions using structured prompt templates and AI-powered analysis to generate comprehensive scoring and matching reports.

## Learning Outcomes
By building this project, you will learn:
- **Structured prompts**: Creating effective prompt templates for consistent AI responses
- **File processing**: Handling multiple file formats (PDF, DOC, TXT) for resume parsing
- **Scoring logic with LLM output**: Implementing intelligent scoring algorithms
- **Data persistence**: Storing and managing candidate and job data
- **Batch processing**: Handling multiple resumes simultaneously

## Technology Stack
- **Backend**: Spring Boot, Spring AI
- **Frontend**: React with file upload components
- **AI Models**: Ollama for local processing
- **Database**: PostgreSQL for data persistence
- **File Processing**: Libraries for PDF, DOC, and text parsing
- **UI**: Modern dashboard for recruiters

## Features
- Job description upload and parsing
- Bulk resume upload and processing
- AI-powered resume-job matching
- Comprehensive scoring system
- Candidate ranking and filtering
- Detailed match analysis reports
- Skills gap identification
- Experience level assessment
- Education and certification matching
- Export functionality for results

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
- `POST /api/jobs` - Create new job posting
- `POST /api/resumes/upload` - Upload candidate resumes
- `POST /api/screening/match` - Match resumes against job description
- `GET /api/screening/results/{jobId}` - Get screening results
- `GET /api/candidates` - List all candidates
- `PUT /api/candidates/{id}/status` - Update candidate status

## Scoring Criteria
- **Skills Match**: Technical and soft skills alignment (40%)
- **Experience Level**: Years and relevance of experience (25%)
- **Education**: Degree requirements and certifications (20%)
- **Keywords**: Job-specific terminology and requirements (15%)

## Key Components
- **Resume Parser**: Extracts structured data from various file formats
- **Job Analyzer**: Processes job descriptions to identify key requirements
- **Matching Engine**: Compares candidates against job criteria
- **Scoring Algorithm**: Generates weighted scores for different criteria
- **Reporting System**: Creates detailed analysis reports

## Dashboard Features
- Job posting management
- Candidate pipeline view
- Screening results visualization
- Bulk actions for candidate management
- Export capabilities for reports

## Contributing
Feel free to contribute to this project by submitting issues or pull requests.

## License
This project is open source and available under the MIT License.