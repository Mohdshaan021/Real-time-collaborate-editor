
# Real-Time Collaborative Code Editor

A real-time collaborative code editor that allows multiple users to write and edit code simultaneously. Built using React, Node.js, Socket.IO, Yjs, and Monaco Editor.

## 🚀 Live Demo

[Try the Live Application](https://real-time-collaborate-editor.vercel.app/)

## ✨ Features

- **Real-Time Collaboration:** Multiple users can edit the same document simultaneously.
- **Monaco Editor:** Powerful code editor with a VS Code-like editing experience.
- **Live User Presence:** Displays usernames of currently connected participants.
- **Yjs Integration:** Synchronizes document changes between users.
- **Socket.IO:** Enables real-time communication between frontend and backend.
- **Dark Theme:** Clean and developer-friendly coding interface.

## 🛠️ Tech Stack

### Frontend
- React.js
- Vite
- Monaco Editor
- Yjs
- y-monaco
- y-socket.io
- Tailwind CSS

### Backend
- Node.js
- Express.js
- Socket.IO
- y-socket.io

## 📂 Project Structure

```text
Real-time-collaborate-editor/
│
├── Backend/
│   ├── package.json
│   └── server.js
│
├── Frontend/
│   ├── public/
│   ├── src/
│   │   ├── app/
│   │   │   └── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

- Node.js
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Mohdshaan021/Real-time-collaborate-editor.git

cd Real-time-collaborate-editor
```

### 2. Setup Backend

```bash
cd Backend

npm install

npm run dev
```

Backend runs on:

```text
http://localhost:3000
```

### 3. Setup Frontend

Open another terminal:

```bash
cd Frontend

npm install

npm run dev
```

Open the local URL provided by Vite in your browser.

**Note:** Configure the Socket.IO connection URL or a development proxy so the frontend connects to the backend server correctly.

## 🔄 How It Works

1. Users enter their usernames to join the editor.
2. A Yjs document is created for collaborative editing.
3. Monaco Editor is connected to the shared Yjs document using MonacoBinding.
4. Socket.IO establishes real-time communication.
5. Yjs synchronizes document updates across connected users.
6. The awareness protocol tracks connected users and displays their usernames.

## 📌 Future Improvements

- Multiple collaboration rooms.
- Live cursor tracking.
- Support for multiple programming languages.
- User authentication and authorization.
- Document saving and persistence.
- Improved error handling.
- Docker-based deployment.

## 👨‍💻 Author

**Mohd Shaan**

- GitHub: [Mohdshaan021](https://github.com/Mohdshaan021)

---

⭐ If you like this project, consider giving it a star!
