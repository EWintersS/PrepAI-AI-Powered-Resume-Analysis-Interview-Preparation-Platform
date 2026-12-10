# PrepAI-AI-Powered-Resume-Analysis-Interview-Preparation-Platform
An AI-powered interview preparation platform that analyzes resumes against job descriptions, identifies skill gaps, generates personalized interview questions, and provides actionable career improvement roadmaps using the MERN stack and Google Gemini AI.
# PrepAI – AI-Powered Resume Analysis & Interview Preparation Platform

PrepAI is an AI-powered career preparation platform designed to help students and job seekers prepare for technical interviews and improve their job readiness.

The platform uses **Google Gemini AI** to analyze resumes, evaluate compatibility with job descriptions, identify skill gaps, and generate personalized interview questions and preparation roadmaps.

Built using the **MERN Stack (MongoDB, Express.js, React.js, Node.js)**, PrepAI combines modern web development with AI-powered analysis to make interview preparation more structured and effective.

## Features

- **AI-Powered Resume Analysis:** Upload your resume in PDF format and get an AI-generated evaluation.
- **Job Description Matching:** Compare your resume with a specific job description to understand your suitability for the role.
- **Job Match Score:** Get an estimated compatibility score based on your resume and the provided job requirements.
- **Skill Gap Analysis:** Identify missing technical skills and areas that need improvement.
- **Interview Question Generation:** Generate relevant technical and behavioral interview questions.
- **Personalized Preparation Roadmap:** Receive a structured, day-wise preparation plan based on identified skill gaps.
- **Secure Authentication:** User registration and login with JWT-based authentication.
- **Database Integration:** Store user information and relevant application data using MongoDB.

## Tech Stack

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3

### Backend
- Node.js
- Express.js
- REST APIs
- JWT Authentication

### Database
- MongoDB
- Mongoose

### AI Integration
- Google Gemini API
- AI-powered resume and job description analysis
- Intelligent interview question generation

### Additional Tools
- Git and GitHub
- PDF Processing
- Postman

## Project Architecture

The application follows a client-server architecture.

1. **Frontend:** React.js provides the user interface for authentication, resume uploads, and displaying AI-generated results.
2. **Backend:** Node.js and Express.js handle API requests, authentication, file processing, and communication with the AI service.
3. **AI Processing:** Google Gemini AI analyzes the uploaded resume and job description to generate relevant insights.
4. **Database:** MongoDB stores user information and application-related data.

## Getting Started

Follow these instructions to run the project locally.

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- MongoDB Atlas account or a local MongoDB instance
- Google Gemini API key
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/PrepAI.git
```

Navigate to the project directory:

```bash
cd PrepAI
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd Backend
```

Install dependencies:

```bash
npm install
```

Create a `.env` file inside the Backend directory.

Add your environment variables:

```env
PORT=3000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

Start the backend server:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal and navigate to the frontend directory:

```bash
cd Frontend
```

Install dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal to access the application.

**Note:** The environment variable names and commands above are examples. Match them with the actual configuration and scripts in your project's source code.

## How to Use

1. Register for an account or log in.
2. Upload your resume in PDF format.
3. Enter the job description for the position you are targeting.
4. Provide the required personal or professional description, if prompted.
5. Submit the information for AI analysis.
6. Review your job match score and resume evaluation.
7. Explore identified skill gaps and generated interview questions.
8. Follow the personalized preparation roadmap.

## Future Enhancements

- Integration with additional AI models.
- ATS-friendly resume improvement suggestions.
- More advanced job recommendation features.
- Interactive mock interview sessions.
- Interview performance tracking.
- Resume export and customization options.

## Security

- JWT-based authentication.
- Environment variables for sensitive configuration.
- Protected backend routes.
- Secure handling of API credentials.

**Important:** Never upload your `.env` file, API keys, database credentials, or other secrets to GitHub.

Make sure your `.gitignore` includes:

```gitignore
node_modules/
.env
dist/
build/
```

## Contributing

Contributions, suggestions, and improvements are welcome.

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a pull request.
