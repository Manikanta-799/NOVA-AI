# NOVA-AI
An AI-powered personal productivity platform for task management, smart planning, notes, voice interaction and productivity analytics.

# 🚀 NOVA AI – Intelligent Personal Life Operating System

![NOVA AI](https://img.shields.io/badge/NOVA-AI-8B5CF6?style=for-the-badge)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react)
![Node.js](https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js)
![Express](https://img.shields.io/badge/Express.js-API-black?style=for-the-badge&logo=express)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow?style=for-the-badge&logo=javascript)

## 💡 About the Project

NOVA AI is an intelligent personal productivity platform designed to bring everyday activities into one centralized workspace.

It provides task management, quick notes, productivity tracking and an interactive command-based assistant through a modern web interface.

The project aims to simplify daily planning, improve productivity and establish a foundation for future AI-powered personal assistance.

## 🎯 Problem Statement

People often depend on multiple applications to manage their daily tasks, notes, schedules and productivity.

Switching between different platforms can make personal organization difficult.

NOVA AI addresses this problem by providing a unified productivity environment where users can manage their activities and interact with a personal assistant.

## 🌟 Key Features

### 1. Intelligent Dashboard
- Overview of total tasks.
- Pending and completed task statistics.
- Productivity completion percentage.
- Daily productivity summary.

### 2. Task Management
- Create new tasks.
- Set task priorities.
- Mark tasks as completed.
- Delete unnecessary tasks.
- View pending activities.

### 3. NOVA Assistant
- Interactive assistant interface.
- Understands supported productivity commands.
- Create tasks through natural-language-style instructions.
- Generate a simple daily plan from pending tasks.
- Check task statistics.

### 4. Smart Notes
- Create and save notes.
- Organize information with titles.
- Delete outdated notes.
- Maintain locally stored information.

### 5. Voice Interaction
- Browser-based speech recognition.
- Convert spoken instructions into text.
- Supports voice input in compatible browsers.

### 6. Modern User Interface
- Futuristic dark theme.
- Responsive dashboard.
- Interactive navigation.
- Productivity-focused layout.
- Modern visual components.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| JavaScript | Application logic |
| CSS3 | Responsive UI design |
| Node.js | Backend runtime |
| Express.js | REST API development |
| JSON | Local data persistence |
| Lucide React | Icons |
| Vite | Frontend development server |
| Web Speech API | Voice input |

## 🏗️ System Architecture

```text
             USER
               |
               v
       REACT FRONTEND
               |
       +-------+-------+
       |       |       |
    Dashboard Tasks   Notes
               |
               v
         NOVA ASSISTANT
               |
               v
        EXPRESS REST API
               |
               v
          NODE.JS
               |
               v
        JSON DATA STORE
```

## 📂 Project Structure

```text
NOVA_AI/
│
├── client/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── style.css
│   │
│   ├── index.html
│   └── package.json
│
├── server/
│   ├── index.js
│   ├── data.json
│   └── package.json
│
├── docs/
│   └── PROJECT_REPORT.md
│
├── package.json
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js 18 or above.
- npm.
- Visual Studio Code.
- Modern web browser.

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/nova-ai-personal-operating-system.git
```

### Step 2: Navigate to the Project

```bash
cd nova-ai-personal-operating-system
```

### Step 3: Install Dependencies

```bash
npm install
npm run install:all
```

### Step 4: Start the Application

```bash
npm run dev
```

### Step 5: Open in Browser

```text
http://localhost:5173
```

Backend API:

```text
http://localhost:5000/api/health
```

## 💬 Example Assistant Commands

Try these commands inside NOVA AI:

```text
Hello

Add task Complete DBMS assignment

Remind me to Submit the project

Plan my day

How many tasks do I have?
```

## 🔌 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/health | Server health check |
| GET | /api/tasks | Retrieve tasks |
| POST | /api/tasks | Create task |
| PATCH | /api/tasks/:id | Update task |
| DELETE | /api/tasks/:id | Delete task |
| GET | /api/notes | Retrieve notes |
| POST | /api/notes | Create note |
| DELETE | /api/notes/:id | Delete note |
| POST | /api/assistant | Process assistant commands |

## 🔒 Data and Privacy

- Starter version stores information locally in a JSON file.
- No account registration is required.
- No external AI provider is required for the current command-based assistant.
- Do not store sensitive personal information in the development version.

## 🚀 Future Enhancements

The following features are planned for future development:

- [ ] Integration with an advanced LLM API.
- [ ] AI-powered natural-language task understanding.
- [ ] Personalized daily scheduling.
- [ ] MongoDB database integration.
- [ ] User authentication and authorization.
- [ ] Automated reminders and notifications.
- [ ] Calendar synchronization.
- [ ] Advanced voice-controlled interaction.
- [ ] Weekly and monthly productivity analytics.
- [ ] AI-generated productivity recommendations.
- [ ] Mobile application using Flutter.
- [ ] Cloud deployment.

## 🧪 Testing

The following basic functional tests can be performed:

- [ ] Backend health check.
- [ ] Create a task.
- [ ] Complete a task.
- [ ] Delete a task.
- [ ] Create and delete notes.
- [ ] Verify dashboard statistics.
- [ ] Test assistant commands.
- [ ] Refresh the application and verify stored data.
- [ ] Test voice input in a supported browser.

## 📈 Project Development Vision

NOVA AI is designed as an extensible personal productivity system.

The current implementation establishes the foundation with a working dashboard, task management, notes and local assistant commands. Future versions will focus on more advanced AI capabilities, intelligent automation, cloud storage and personalized productivity assistance.

## 👨‍💻 Developer

**Developed by:** Manikanta

**GitHub:** [Manikanta-799](https://github.com/Manikanta-799)

**Domain:** Information Technology | Full Stack Development | Artificial Intelligence

---

⭐ If you find this project interesting, consider giving the repository a star!

**NOVA AI – Organize Smarter. Think Faster. Achieve More.**
