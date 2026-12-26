# Gemini Chatbot

A simple conversational AI chatbot built using **LangChain** and **Google Gemini 2.5 Flash**. It maintains conversation history, allowing the model to use previous messages as context while responding to the user.

## Tech Stack
- Python
- LangChain
- Google Gemini 2.5 Flash
- Google Generative AI API
- Python-dotenv

## Features
- Interactive command-line chatbot.
- Powered by Google's Gemini 2.5 Flash model.
- Maintains conversation history using LangChain message types.
- Supports system instructions to define the assistant's behaviour.
- Uses environment variables to securely manage API keys.

## Project Setup

**1. Clone the repository**
```bash
git clone <repository-url>
cd <project-folder>
```

**2. Create a virtual environment**
```bash
python -m venv myenv
```

**3. Activate the virtual environment**

Windows:
```bash
myenv\Scripts\activate
```

**4. Install dependencies**
```bash
pip install -r requirements.txt
```

**5. Configure API Key**

Create a `.env` file in the project root:

```env
GOOGLE_API_KEY=your_google_api_key
```

Get your API key from [Google AI Studio](https://aistudio.google.com/).

**6. Run the chatbot**
```bash
python chatbot.py
```

## Usage

- Enter your message in the terminal.
- The chatbot generates responses using Gemini.
- Previous messages are retained as conversation context.
- Type `exit` to terminate the chatbot.
