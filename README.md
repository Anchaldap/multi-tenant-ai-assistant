# 🚀 Multi-Tenant AI Assistant

## 📌 Overview

This project is a **multi-tenant AI assistant** built using **Next.js, MongoDB, and React Query**.
It demonstrates a scalable architecture with a **config-driven admin dashboard** and a **chat system**.

---

## 🛠️ Tech Stack

* **Frontend:** Next.js (App Router), React, TypeScript
* **Backend:** Next.js API Routes
* **Database:** MongoDB (Mongoose)
* **State Management:** TanStack React Query
* **Styling:** Tailwind CSS

---

## ✨ Features

* 🧠 AI Chat Interface (simulated responses)
* 🏢 Multi-tenant architecture (project-based)
* 📊 Admin Dashboard (dynamic UI from MongoDB)
* ⚡ Layered architecture (API, Services, Models)
* 🔄 Real-time UI updates using React Query

---

## 📂 Project Structure

```
ai-assistant/
│
├── app/                     # Next.js App Router
│   ├── page.tsx            # Chat UI
│   ├── layout.tsx          # Root layout with Providers
│   ├── providers.tsx       # React Query Provider
│   ├── admin/
│   │   └── page.tsx        # Admin Dashboard
│   └── api/
│       └── chat/
│           └── route.ts    # Chat API
│
├── lib/
│   └── db.ts               # MongoDB connection
│
├── models/                 # Mongoose schemas
│   ├── Project.ts
│   ├── User.ts
│   ├── Conversation.ts
│   └── DashboardConfig.ts
│
├── services/
│   └── chatService.ts      # Business logic
│
├── hooks/
│   └── useChat.ts          # React Query hook
│
├── public/
├── .env.local              # Environment variables (not committed)
├── package.json
└── README.md
```

---

## 🏗️ Architecture

The project follows a **layered architecture**:

* **UI Layer (`app/`)** → Pages and UI
* **Hooks Layer (`hooks/`)** → API interaction via React Query
* **API Layer (`app/api/`)** → Backend endpoints
* **Service Layer (`services/`)** → Business logic
* **Data Layer (`models/`, `lib/`)** → MongoDB

This ensures **scalability, maintainability, and clean separation of concerns**.

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```bash
git clone <your-repo-link>
cd multi-tenant-ai-assistant
```

### 2. Install dependencies

```bash
npm install
```

### 3. Add environment variables

Create a `.env.local` file:

```env
MONGO_URI=your_mongodb_connection_string
```

---

### 4. Run the project

```bash
npm run dev
```

---

## 🌐 Routes

* **Chat UI:** http://localhost:3000
* **Admin Dashboard:** http://localhost:3000/admin

---

## 🗄️ MongoDB Setup

Create:

* **Database:** `ai-assistant`
* **Collection:** `dashboardconfigs`

Insert this document:

```json
{
  "projectId": "123",
  "widgets": [
    { "type": "stats", "title": "Users" },
    { "type": "chart", "title": "Revenue" }
  ]
}
```

---

## 🔥 How It Works

* Chat messages are sent via API → stored in MongoDB
* Admin dashboard reads config from MongoDB
* UI updates dynamically based on database data

👉 Changing MongoDB data instantly updates the UI — no code changes needed

---

## 🎥 Demo Instructions

1. Open Admin Dashboard
2. Modify MongoDB document
3. Refresh page
4. UI updates dynamically

---

## 📌 Notes

* Authentication is mocked
* AI responses are currently simulated

---

## 🚀 Future Improvements

* 🔗 Real AI integration (OpenRouter / Gemini)
* 🔐 Authentication system
* ☁️ Deployment on Vercel
* 📈 Advanced analytics dashboard

---

## 📎 Submission Checklist

* ✅ Chat working
* ✅ MongoDB connected
* ✅ Admin dashboard dynamic
* ✅ Clean architecture
* ✅ README completed

---

## 👨‍💻 Author

Developed as part of a Full Stack Developer assignment.
