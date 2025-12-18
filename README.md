# SendMoney AI Agent

A conversational AI agent that guides users through the money transfer process, intelligently collecting and validating transaction information using Google Gemini AI.

## 🎯 Why This Project?

This project demonstrates a modern approach to **structured data collection through natural conversation**. Instead of traditional forms, users interact with an AI assistant that:

- **Understands natural language**: Accepts information in any order and format
- **Validates in real-time**: Detects errors and ambiguities before finalizing
- **Adapts to context**: Intelligent inference of currencies, countries, and methods
- **Supports multiple languages**: Automatically detects and responds in the user's language
- **Maintains context**: Manages conversational state through persistent sessions

## 🏗️ Architecture

The system follows a layered architecture that separates responsibilities and enables scalability:

```text
┌─────────────────────────────────────────────────────────────┐
│                    Frontend (Next.js 16)                     │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   UI/UX      │  │  State Panel │  │  Chat Bubble │      │
│  │  (React)     │  │  (React)     │  │  (React)     │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                 │               │
│         └─────────────────┼─────────────────┘               │
│                           │                                 │
│                    ┌──────▼───────┐                         │
│                    │  API Route   │                         │
│                    │  /api/chat   │                         │
│                    └──────┬───────┘                         │
└──────────────────────────┼──────────────────────────────────┘
                           │ HTTP POST
                           │ (session_id, userMessage, history)
┌──────────────────────────▼──────────────────────────────────┐
│              Backend (FastAPI - Python)                      │
│  ┌────────────────────────────────────────────────────┐     │
│  │         /api/chat endpoint                          │     │
│  │  - Input validation                                │     │
│  │  - Session management                              │     │
│  └──────────────────┬─────────────────────────────────┘     │
│                     │                                        │
│              ┌──────▼───────┐                               │
│              │ Agent Service │                               │
│              │  (agent.py)   │                               │
│              └──────┬───────┘                               │
└─────────────────────┼───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│         Google Agent Development Kit (ADK)                  │
│  ┌────────────────────────────────────────────────────┐     │
│  │  LlmAgent                                          │     │
│  │  - Session management (InMemorySessionService)     │     │
│  │  - State callbacks                                 │     │
│  │  - Structured response schema                      │     │
│  └──────────────────┬─────────────────────────────────┘     │
└─────────────────────┼───────────────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────────────┐
│              Google Gemini 2.5 Flash                         │
│  - Natural language processing                               │
│  - Entity extraction (country, amount, name, method)         │
│  - Contextual validation and inference                      │
│  - Structured JSON responses                                │
└──────────────────────────────────────────────────────────────┘
```

### Key Components

**Frontend (Next.js)**
- **`src/app/page.tsx`**: Main component that manages local state, sessions, and UI
- **`src/app/api/chat/route.ts`**: API proxy that forwards requests to Python backend
- **`src/components/StatePanel.tsx`**: Real-time visualization of transfer state
- **`src/components/ChatBubble.tsx`**: Message component with promotion support

**Backend (FastAPI)**
- **`backend/main.py`**: FastAPI server with `/api/chat` endpoint and CORS configured
- **`backend/agent.py`**: Agent service that encapsulates Google ADK and business logic
- **`backend/types.py`**: Pydantic models for validation and strong typing

## 🔄 Data Flow

1. **User sends message** → Frontend captures input and adds to local history
2. **Frontend → API Route** → POST to `/api/chat` with `userMessage`, `messageHistory`, and `sessionId`
3. **API Route → FastAPI** → Proxy forwards request to Python backend (port 8000)
4. **FastAPI → Agent Service** → Retrieves/creates session via ADK, prepares context with current state
5. **Agent Service → Gemini** → Sends structured prompt with system instructions, state, and history
6. **Gemini → Agent Service** → Returns structured JSON with `agentResponse`, `updatedState`, and `promo`
7. **State Callback** → ADK automatically updates `session.state` with new state
8. **Agent Service → FastAPI** → Returns complete `AgentResponse`
9. **FastAPI → Frontend** → Response propagated back through proxy
10. **Frontend updates UI** → Displays agent response, updates state panel and history

### Session Management

- Each conversation has a unique `session_id` generated in the frontend
- ADK maintains persistent state in memory using `InMemorySessionService`
- State is prefixed with `transfer:` for organization (e.g., `transfer:destinationCountry`)
- Sessions allow corrections and conversation continuity without losing context

## 🤖 Artificial Intelligence

### Model and Configuration

- **Model**: Google Gemini 2.5 Flash (optimized for speed and cost)
- **Temperature**: 0.1 (low for consistent and deterministic responses)
- **Output Format**: Structured JSON (`application/json`)
- **Schema**: Validation via Pydantic `AgentResponse` with required fields

### System Instructions (System Prompt)

The agent operates with detailed instructions that define:

1. **Data Collection**: 4 required fields (country, amount, full name, method)
2. **Strict Validation**: Lists of supported countries and methods, currency mapping
3. **Language Detection**: Responds in the same language as the user's latest message
4. **Entity Guardrails**: Prevents confusion between name, country, and method
5. **Intelligent Inference**:
   - Currency based on destination country
   - Country from known cities
   - Full name validation (first + last)
6. **Ambiguity Handling**: Clarifying questions when needed
7. **Completion**: Only completes when all fields are valid and user confirms

### State Callback

The ADK uses an `after_model_call` callback that:
- Extracts JSON from LLM response
- Validates structure via Pydantic
- Automatically updates `session.state`
- Allows ADK to be the single source of truth for state

## ✨ Features

- 🤖 **Conversational AI**: Google Gemini 2.5 Flash for natural language processing
- 💬 **Intuitive Interface**: Chat-based UI for information collection
- 📊 **Real-time Tracking**: Live visualization of collected details
- ✅ **Smart Validation**: Automatically validates countries and methods
- 🌍 **Multi-language**: Detects and responds in the user's language
- 📱 **Responsive Design**: Works seamlessly on desktop and mobile
- 🔄 **Session Management**: Maintains context across multiple interactions

## Getting Started

### Prerequisites

- Node.js 18+ or Bun
- Python 3.11+
- A Google Gemini API key ([Get one here](https://aistudio.google.com/app/apikey))

### Installation

1. Install frontend dependencies:
```bash
npm install
# or
bun install
```

2. Create a `.env` file in the root directory:
```env
GEMINI_API_KEY=your_api_key_here
PYTHON_SERVICE_URL=http://localhost:8000
```

3. Set up the Python backend:
```bash
python -m venv .venv
source .venv/bin/activate      # Linux/Mac
# or
.venv\Scripts\activate         # Windows PowerShell
pip install -r requirements.txt
```

4. Run the development servers:
```bash
npm run dev:python   # start FastAPI + ADK agent
npm run dev          # start Next.js
# or run both
npm run dev:all
# or use the Makefile
make dev-backend     # (same as npm run dev:python)
make dev-frontend    # (same as npm run dev)
make dev             # (same as npm run dev:all)
```

5. Open [http://localhost:3000](http://localhost:3000) in your browser.

### Starting services independently

- **Backend only**
  ```bash
  # manual
  source .venv/bin/activate      # or .\.venv\Scripts\Activate.ps1
  uvicorn backend.main:app --reload --port 8000

  # or via npm / make
  npm run dev:python
  make dev-backend
  ```
- **Frontend only**
  ```bash
  npm run dev
  make dev-frontend
  ```

Ensure the backend is already running (port `8000`) before starting the frontend, otherwise the Next.js proxy will return errors.

### Docker workflow

You can run everything inside a single Docker container:

```bash
make docker-build           # docker build -t felix-app:latest .
make docker-run             # exposes 3000 (Next.js) and 8000 (FastAPI)
make docker-logs            # tail container logs
make docker-shell           # enter the container
make docker-stop            # stop the running container
```

All Docker commands load environment variables from `.env` automatically if the file exists.

## Project Structure

```text
backend/
├── agent.py            # Google ADK LlmAgent wrapper
├── main.py             # FastAPI service
└── types.py            # Shared Pydantic models

src/
├── app/
│   ├── api/chat/route.ts  # Next.js API proxy → FastAPI
│   ├── layout.tsx
│   ├── page.tsx
│   └── globals.css
├── components/
│   ├── ChatBubble.tsx
│   └── StatePanel.tsx
└── types.ts
```

## Available Scripts

- `npm run dev` / `make dev-frontend` - Start the Next.js dev server
- `npm run dev:python` / `make dev-backend` - Start the FastAPI + ADK backend
- `npm run dev:all` / `make dev` - Run both frontend and backend in parallel
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint
- `npm run type-check` - Check TypeScript types
- `make install` - Install both frontend and backend dependencies
- `make docker-*` - Build, run, debug or stop the Docker container

## 📋 How It Works

The agent collects four essential pieces of information through natural conversation:

1. **Destination Country** - Where the money will be sent
2. **Amount** - Transfer amount (automatic currency inference based on country)
3. **Beneficiary Name** - Full name (first + last) of the recipient
4. **Delivery Method** - Bank Deposit, Cash Pickup, or Mobile Wallet

### Collection Process

The agent doesn't follow a rigid order. Users can provide information in any sequence:

```text
User: "I want to send 500 reais to Brazil"
Agent: [Updates: country=Brazil, amount=500 BRL]
       "Who would you like to send it to?"

User: "João Silva"
Agent: [Updates: beneficiaryName=João Silva]
       "How would you like João to receive it? Bank deposit, cash pickup, or mobile wallet?"

User: "Bank"
Agent: [Updates: deliveryMethod=Bank Deposit, isComplete=true]
       "Perfect! Please confirm the details: 500 BRL to João Silva in Brazil via Bank Deposit. Is this correct?"
```

### Validations and Inferences

- **Country Validation**: If country is not supported, lists available options
- **Currency Inference**: If country is known but currency not specified, uses automatic mapping
- **Currency Validation**: Alerts if specified currency doesn't match the country
- **Full Name**: Requires first + last name, asks for clarification if incomplete
- **Entity Correction**: Prevents confusion (e.g., "Brazil" cannot be a beneficiary name)
- **Retroactive Corrections**: Allows correcting previous fields at any time

## Supported Countries

USA, Mexico, India, Philippines, Canada, UK, Brazil, France, Germany, Japan

## Supported Delivery Methods

- Bank Deposit
- Cash Pickup
- Mobile Wallet

## Tech Stack

- **Frontend**: Next.js 16 (App Router) + TypeScript + Tailwind CSS v4
- **Backend**: FastAPI + Google Agent Development Kit (ADK)
- **AI Model**: Google Gemini 2.5 Flash
- **Icons**: Lucide React

## License

Private project
