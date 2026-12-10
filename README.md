# AI Digital Twin – Sinchana Hegde

An AI-powered digital twin that represents my professional journey, technical expertise, personality, interests and experiences. It allows people to interact with an AI assistant that can answer questions about me through a conversational interface.

🌐 **Live Demo:** [Try my AI Digital Twin](https://sinchana-digital-twin.onrender.com/)

## About the Project

This project explores building a personalized AI assistant that acts as my digital representation.

Unlike a generic chatbot, the application uses personal and professional context to generate relevant, context-aware responses. It can answer questions about education, career, technical experience, projects, hobbies, interests and personality.

The goal is to explore Generative AI and understand how LLM-powered applications work by building a practical application from the ground up.

## Features

- **Personalized Conversations:** Interact with an AI representation of me.
- **Professional Context:** Answer questions about my education, work experience, technical skills and projects.
- **Personal Context:** Understand my hobbies, interests, personality and preferences.
- **Context-Aware Responses:** Uses personal information and background documents to generate relevant answers.
- **Tool Calling:** Explore how LLMs can identify and invoke external functions to extend their capabilities.
- **Conversational Interface:** Built using Gradio for an interactive chat experience.
- **Mobile Notifications:** Sends mobile push notifications using the Pushover API when the digital twin encounters questions it cannot answer.
- **Contact Collection:** Collects email addresses from visitors interested in connecting with me for follow-up.

## Technology Stack

- **Programming Language:** Python
- **LLM:** OpenAI (GPT)
- **LLM Integration:** OpenAI API
- **AI Concepts:** Generative AI, Prompt Engineering, Conversation History, Tool Calling
- **Frontend:** Gradio
- **Notifications:** Pushover API
- **Deployment:** Render
- **Version Control:** Git and GitHub

## How It Works

1. A user sends a message through the Gradio chat interface.
2. The application prepares the prompt using conversation history and relevant personal and professional context.
3. The prompt is sent to the LLM through the OpenAI API.
4. The LLM generates a response based on the supplied context.
5. When a request requires a tool, the application handles the LLM's tool call, executes the corresponding Python function and sends the tool result back to the LLM.
6. The application displays the response in the chat interface.
7. **Unknown Questions:** If the digital twin cannot answer a question, it records the question and triggers a Pushover mobile notification so I can review it.
8. **Contact Requests:** If a visitor wants to connect, the digital twin asks for their email address and records it for follow-up.

## Project Structure

```text
sinchana-digital-twin/
│
├── app.py                  # Main Gradio application
├── context.py              # Personal and professional context
├── tools.py                # Tool definitions and implementations
├── styles.py               # Application styling
├── requirements.txt        # Python dependencies
├── README.md               # Project documentation
│
├── linkedin.pdf            # User-provided LinkedIn profile or resume (not included)
└── summary_sinchana.txt    # User-provided personal summary (not included)
```

## Personalizing Your Digital Twin

The application uses personal and professional information to generate context-aware responses. To create you

r own digital twin, provide the following files in the project's root directory:

### 1. LinkedIn Profile or Resume

Create a PDF containing your professional information.

- Export your LinkedIn profile as a PDF, or use your resume.
- Save the file as `linkedin.pdf`.
- This provides your education, work experience, technical skills and projects.

### 2. Personal Summary

Create a text file named `summary_sinchana.txt` containing information about yourself, such as:

- Personal and educational background
- Professional experience and career journey
- Technical skills and interests
- Hobbies, personality and preferences
- Career goals and aspirations

You can customize the filename and update the corresponding file reference in `context.py` if you prefer a different name.

**Note:** These personal context files are intentionally excluded from the public repository. Add your own files locally before running the application. Do not commit personal documents or sensitive information to GitHub.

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

### 4. Add Your Personal Context Files

Add the following files to the project's root directory:

- `linkedin.pdf`
- `summary_sinchana.txt`

Refer to the [Personalizing Your Digital Twin](#personalizing-your-digital-twin) section for details.

### 5. Configure Pushover Notifications

Pushover is used to send mobile notifications when the digital twin encounters questions it cannot answer.

1. Install the [Pushover mobile app](https://pushover.net/) on your phone.
2. Create a Pushover account and sign in.
3. Find your **User Key** in your Pushover dashboard.
4. Create a new application on the Pushover website to obtain your **API Token**.
5. Keep both credentials handy for the next step.

### 6. Configure Environment Variables

Create a `.env` file in the project's root directory and add the required credentials:

```env
OPENAI_API_KEY=your_api_key
PUSHOVER_USER=your_user_key
PUSHOVER_TOKEN=your_app_token
```

Replace the placeholder values with your actual credentials.

**Important:** Never commit your `.env` file to GitHub or expose your API credentials.

### 7. Run the Application

Start the application locally:

```bash
python app.py
```

Open the local URL displayed in your terminal to interact with your digital twin.

## Deployment

The application is deployed using [Render](https://render.com/).

The required environment variables, including the OpenAI API key and Pushover credentials, are configured securely under the Render service's **Environment** settings.

**Live Demo:** [Try my AI Digital Twin](https://sinchana-digital-twin.onrender.com/)

**Note:** The application is hosted on Render's free tier, so it may take a little time to wake up after a period of inactivity.

---

## Future Enhancements

- Improve context retrieval and response accuracy.
- Explore additional LLM capabilities and tool integrations.
- Expand the digital twin's ability to handle different types of interactions.
