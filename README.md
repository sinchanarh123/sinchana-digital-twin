# AI Digital Twin – Sinchana Hegde

An AI-powered digital twin that represents my professional journey, technical expertise, personality, interests and experiences. It allows people to interact with an AI assistant that can answer questions about me through a conversational interface.

🌐 **Live Demo:** [Try my AI Digital Twin](https://sinchana-digital-twin.onrender.com/)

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
- **Mobile Notifications:** Sends real-time mobile push notifications using the Pushover API.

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
7. If the digital twin cannot answer a question, it records the question and triggers a Pushover mobile notification so I can review it.
8. Contact Requests: If a visitor wants to connect, the digital twin asks for their email address and records it for follow-up.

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

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd sinchana-digital-twin
```

### 2. Create and Activate a Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Pushover Notifications

Pushover is used to send mobile notifications when the digital twin encounters questions it cannot answer.

1. Install the [Pushover mobile app](https://pushover.net/) on your phone.
2. Create a Pushover account and sign in.
3. Find your **User Key** in your Pushover dashboard.
4. Create a new application on the Pushover website to obtain your **API Token**.
5. Keep both credentials handy for the next step.

### 5. Configure Environment Variables

Create a `.env` file in the project's root directory and add the required credentials:

```env
OPENAI_API_KEY=your_api_key
PUSHOVER_USER=your_user_key
PUSHOVER_TOKEN=your_app_token
```

Replace the placeholder values with your actual credentials.

**Important:** Never commit your `.env` file to GitHub or expose your API credentials.

### 6. Run the Application

Start the application locally:

```bash
python app.py
```

Open the local URL displayed in your terminal to interact with your digital twin.

## Deployment

The application is deployed using [Render](https://render.com/).

The required environment variables, including the LLM API key and Pushover credentials, are configured securely under the Render service's **Environment** settings.

**Live Demo:** [Add your Render application URL here](YOUR_RENDER_APP_URL)

---
