# Welcome to CourseHub 👋

CourseHub is a modern, full-stack e-learning platform that supports:
- Student & Teacher dashboards
- Google OAuth login (via Auth0)
- Course enrollment, upload, and progress tracking
- AI-powered chatbot per course using Google Gemini
- Future plans for RAG-based recommendation engine using OpenAI embeddings

> ⚙️ Built for production-quality interview showcase, with clean modular code structure.

# 🛠️ Project Setup

## Prerequisites
- Node.js (v18+)
- MongoDB
- Auth0 account
- Gemini API Key (Google AI Studio)

## Backend
```bash
cd backend
npm install
npm run dev

## Frontend
cd frontend
npm install
npm run dev


# Environment Variables
## Backend
PORT=5000
MONGO_URI=<your-mongo-url>
AUTH0_DOMAIN=
AUTH0_CLIENT_ID=
GEMINI_API_KEY=

## Frontend
VITE_AUTH0_DOMAIN=
VITE_AUTH0_CLIENT_ID=


---

### 🧱 `Folder Structure`
```md
# 📁 Folder Structure (Backend)

backend/
│
├── controllers/
│ ├── authController.js
│ ├── courseController.js
│ └── ai/
│ ├── chatController.js
│ └── recommendController.js
│
├── models/
│ ├── User.js
│ ├── Course.js
│ └── AiSession.js
│
├── routes/
│ ├── authRoutes.js
│ ├── courseRoutes.js
│ └── aiRoutes.js
│
├── services/
│ ├── geminiClient.js
│ └── promptBuilder.js

yaml
Copy
Edit

---

### 🔐 `OAuth Flow`
```md
# 🔐 OAuth Integration (Auth0 + Google)

CourseHub uses Auth0 for handling Google OAuth.

- Custom login screen with Google button
- Detects if user already exists, auto-logs in
- If new, shows a custom "Select Role" screen
- Stores user role (`student` or `teacher`) in token

See: `OauthRoleSelection.jsx` and `registerOauthUser` controller
🤖 Gemini AI Chatbot
md
Copy
Edit
# 🤖 AI Chatbot (Course-wise)

CourseHub integrates Google Gemini API for contextual chatbot support inside the course detail page.

## Features
- Memory retained per course
- Session-based prompt handling
- Tailored Gemini prompts per course title

## Prompt Sample
```txt
User is on course: "React Mastery"
User asked: "How do I create custom hooks?"

Respond as an expert teaching assistant for this course.
Folder
controllers/ai/chatController.js

services/geminiClient.js

models/AiSession.js (for storing chat history)

yaml
Copy
Edit

---

### 🔮 `Future: RAG + OpenAI`
```md
# 🔮 Future Plan: Vector-Based RAG (Retrieval-Augmented Generation)

We plan to upgrade Gemini chatbot using OpenAI + embeddings to support:
- Document-based context
- Full-text course material understanding
- Memory from lecture PDFs

Steps:
1. Embed course PDFs using `openai-embeddings`
2. Store vectors in Pinecone or Qdrant
3. Search similar chunks per query
4. Inject context into Gemini prompt

> "Gemini will answer; OpenAI will power the knowledge." 🔥
