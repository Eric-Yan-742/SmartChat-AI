# SmartChat AI

An AI-powered chat application with a React frontend and Node.js backend. The app lets users have conversations with OpenAI's language models through a clean, responsive chat interface with features like multiple chat sessions, emoji support, and persistent chat history.

## Tech Stack

### Frontend (`frontend/`)

| Technology | Purpose |
|------------|---------|
| **React 18** | UI library for building the chat interface |
| **Vite 5** | Fast build tool and development server with hot module replacement |
| **Emoji Mart** | Emoji picker component for adding emojis to messages |
| **UUID** | Generates unique IDs for chat sessions |
| **ESLint** | Code linting and style enforcement |

### Backend (`backend/`)

| Technology | Purpose |
|------------|---------|
| **Node.js** | JavaScript runtime for the server |
| **Express 4** | Web framework for handling API routes |
| **dotenv** | Loads environment variables from `.env` file |
| **CORS** | Enables cross-origin requests between frontend and backend |

## Project Structure

```
SmartChat-AI/
├── frontend/          # React frontend
│   ├── src/
│   │   ├── Components/   # Chat UI components
│   │   ├── App.jsx       # Root component
│   │   └── main.jsx      # Entry point
│   ├── index.html
│   ├── vite.config.js
│   └── package.json
├── backend/               # Express backend
│   ├── index.js          # Server entry point & API routes
│   ├── .env.example      # Environment variable template
│   └── package.json
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- **Node.js** (v18 or higher recommended)
- **npm** (comes with Node.js)
- An **OpenAI API key**

### 1. Clone the repository

```bash
git clone <repository-url>
cd SmartChat-AI
```

### 2. Install dependencies

Install dependencies for both frontend and backend:

```bash
cd frontend
npm install

cd ../backend
npm install
```

### 3. Set up the API key

1. Go to [OpenAI's API keys page](https://platform.openai.com/api-keys) and create a new API key
2. In the `backend/` folder, copy the example environment file and add your key:

```bash
cd backend
cp .env.example .env
```

3. Open `backend/.env` and replace the placeholder with your actual API key:

```
OPENAI_API_KEY=sk-your-actual-api-key-here
PORT=3001
```

> **Note:** Never commit your `.env` file. It is excluded by `.gitignore`.

### 4. Run the application

You need to run both the backend and frontend. Open two terminals:

**Terminal 1 - Start the backend:**

```bash
cd backend
npm run dev
```

The server will start on `http://localhost:3001`.

**Terminal 2 - Start the frontend:**

```bash
cd frontend
npm run dev
```

The app will open at `http://localhost:5173`.

## Build for Production

To create a production build of the frontend:

```bash
cd frontend
npm run build
```

The output will be in `frontend/dist/`.
