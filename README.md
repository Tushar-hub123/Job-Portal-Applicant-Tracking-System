# 💼 CareerFlow – AI-Powered Job Portal & Applicant Tracking System

A full-stack **Job Portal and Applicant Tracking System (ATS)** built using the MERN stack, integrated with **Google Gemini AI**. CareerFlow connects candidates and recruiters through a role-based recruitment platform while providing an AI-powered career assistant for resume improvement, interview preparation, and career guidance.

The platform supports dedicated Candidate, Recruiter, and Admin dashboards, secure authentication, job application management, and persistent AI chatbot conversations.

---

## 🌐 Live Deployment

- **Frontend (Vercel):** https://job-portal-applicant-tracking-syste.vercel.app
- **Backend API (Render):** https://job-portal-applicant-tracking-system.onrender.com

---

## 🚀 Features

### 👨‍💻 Candidate

- Candidate registration and login.
- Secure authentication and profile management.
- Upload and manage resumes.
- Browse, search, and filter available jobs.
- View detailed job descriptions.
- Apply for jobs and prevent duplicate applications.
- Track submitted applications and their status.

### 🧑‍💼 Recruiter

- Secure recruiter authentication.
- Dedicated recruiter dashboard.
- Create, update, and delete job postings.
- View and manage posted jobs.
- View applicants for each job.
- Access candidate information and resumes.
- Download and review candidate resumes.
- Shortlist or reject applications.
- Track application status throughout the recruitment process.

### 🔐 Admin

- Dedicated admin dashboard.
- Manage platform users.
- Oversee job postings.
- Monitor and manage applications.
- Centralized administrative control.

### 🤖 CareerFlow AI – Intelligent Career Assistant

- Integrated **Google Gemini AI** to build an interactive AI-powered career assistant.
- Provides personalized guidance for resume improvement and career development.
- Helps candidates prepare for technical and HR interviews.
- Offers assistance with technical skills and career-related queries.
- Available to authenticated users through the dashboard interface.
- Provides a dedicated welcome message and login guidance for guest users.

### 💬 AI Chat History & Conversation Management

- Persistent conversation storage using MongoDB.
- Create new AI conversations.
- Retrieve and access previous conversations.
- Open existing conversations and continue chatting.
- Delete unwanted conversations.
- Maintain conversation history across sessions for authenticated users.

### 🔒 Security & Authentication

- JWT-based authentication.
- Role-based authorization for Admin, Recruiter, and Candidate.
- Protected frontend routes and backend API endpoints.
- Authentication middleware for verifying user access.
- Secure handling of sensitive configuration through environment variables.
- Account-specific chatbot requests using authenticated API calls.

---

## 🛠️ Tech Stack

### Frontend
- React.js
- JavaScript
- HTML5
- CSS3
- React Router
- Axios

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose
- JWT Authentication
- Multer for file uploads

### AI Integration
- Google Gemini AI
- Google GenAI SDK (`@google/genai`)

### Development Tools
- Git
- GitHub
- VS Code
- Postman
- Vercel
- Render

---

## 🏗️ Project Architecture

```text
Job-Portal-Applicant-Tracking-System/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   └── Chatbot.jsx
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── config/
│   ├── controllers/
│   │   ├── chatController.js
│   │   └── chatHistoryController.js
│   ├── middleware/
│   ├── models/
│   │   └── Chat.js
│   ├── routes/
│   │   ├── chatRoutes.js
│   │   └── chatHistoryRoutes.js
│   ├── uploads/
│   ├── server.js
│   └── package.json
│
└── README.md
```

---

## 🔄 Application Workflow

```text
                    CAREERFLOW JOB PORTAL
                              |
              +---------------+---------------+
              |               |               |
            Admin          Candidate        Recruiter
              |               |               |
         Admin Login      User Login      Recruiter Login
              |               |               |
        Admin Dashboard  Candidate Dashboard Recruiter Dashboard
              |               |               |
         Manage Users     Browse Jobs       Manage Jobs
              |               |               |
         Manage Jobs      Apply for Jobs    View Applicants
              |               |               |
       Manage Applications Upload Resume    Review Applications
              |               |               |
              +---------------+---------------+
                              |
                       AI CAREER ASSISTANT
                              |
                        Gemini AI API
                              |
                +-------------+-------------+
                |             |             |
             Resume       Interview       Career
           Improvement   Preparation     Guidance
                |             |             |
                +-------------+-------------+
                              |
                    MongoDB Chat History
                              |
                 Create / View / Delete Chats
```

---

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/Tushar-hub123/Job-Portal-Applicant-Tracking-System.git

cd Job-Portal-Applicant-Tracking-System
```

### 2. Backend Setup

```bash
cd backend

npm install
```

Create a `.env` file inside the `backend` directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

Add any other environment variables required by your backend configuration.

Start the backend server:

```bash
npm start
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

The frontend will run on the Vite development server, usually:

```text
http://localhost:5173
```

---

## 🤖 AI Chatbot Functionality

CareerFlow AI uses Google's Gemini AI to provide career-related assistance.

The chatbot supports the following operations:

| Operation | Description |
|---|---|
| Send Message | Send career-related queries to Gemini AI |
| New Chat | Start a fresh conversation |
| Chat History | Retrieve previously saved conversations |
| Open Chat | Continue an existing conversation |
| Delete Chat | Remove a saved conversation |

**Backend API routes:**

```text
POST   /api/chat
GET    /api/chats
GET    /api/chats/:id
DELETE /api/chats/:id
```

Chat endpoints require authentication.

---

## 🚀 Deployment

The application is deployed using:

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** MongoDB Atlas
- **AI Integration:** Google Gemini API

The frontend communicates with the deployed backend through RESTful APIs.

---

## 🎯 Project Objective

CareerFlow aims to simplify the recruitment process by connecting candidates and recruiters through a centralized job portal while enhancing the candidate experience with AI-powered career assistance.

It combines full-stack web development, secure authentication, applicant tracking, database management, and generative AI into a single platform.

---


