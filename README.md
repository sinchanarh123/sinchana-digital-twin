# AI Digital Twin – Sinchana Hegde

An AI-powered digital twin that represents my professional journey, technical expertise, personality, interests and experiences. It allows people to interact with an AI assistant that can answer questions about me through a conversational interface.

## About the Project

This project explores building a personalized AI assistant that acts as my digital representation.

Unlike a generic chatbot, the application uses my personal and professional context to generate relevant, context-aware responses. It can answer questions about my education, career, technical experience, projects, hobbies, interests and personality.

The goal is to explore Generative AI and understand how LLM-powered applications work by building a practical application from the ground up.

## Features

- **Personalized Conversations:** Interact with an AI representation of me.
- **Professional Context:** Answer questions about my education, work experience, technical skills and projects.
- **Personal Context:** Understand my hobbies, interests, personality and preferences.
- **Context-Aware Responses:** Uses personal information and background documents to generate relevant answers.
- **Tool Calling:** Explore how LLMs can identify and invoke external functions to extend their capabilities.
- **Conversational Interface:** Built using Gradio for an interactive chat experience.

## Technology Stack

- **Programming Language:** Python
- **LLM:** OpenAI
- **LLM Integration:** Direct API interaction
- **AI Concepts:** Generative AI, Prompt Engineering, Conversation History, Tool Calling
- **Frontend:** Gradio
- **Deployment:** Render
- **Version Control:** Git and GitHub

## How It Works

1. A user sends a message through the Gradio chat interface.
2. The application prepares the prompt using the conversation history and relevant personal context.
3. The prompt is sent directly to the LLM through its API.
4. The LLM generates a response based on the supplied context.
5. The application displays the response in the chat interface.
6. When a request requires a tool, the application handles the LLM's tool call, executes the corresponding Python function and sends the tool result back to the LLM.

## Project Structure

```text
sinchana-digital-twin/
│
├── app.py              # Main Gradio application
├── context.py          # Personal and professional context
├── tools.py            # Tool definitions and implementations
├── styles.py           # Application styling
├── requirements.txt    # Python dependencies
├── summary.txt         # Personal background and interests
├── linkedin.pdf        # Professional profile context
└── README.md           # Project documentation
```

## Running Locally

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd sinchana-digital-twin
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a local `.env` file with the credentials required by the application:

```env
OPENAI_API_KEY=your_api_key
PUSHOVER_USER=your_user_key
PUSHOVER_TOKEN=your_app_token
```

Never commit your `.env` file or expose API credentials.

### 5. Run the application

```bash
python app.py
```

## Deployment

The application is deployed using [Render](https://render.com).

**Live Demo:** Add your Render application URL here after deployment.

---

