# Enhanced Q&A Chatbot With Ollama

This is a simple Streamlit web application that serves as a Question & Answer chatbot. It leverages large language models (LLMs) hosted locally via Ollama.

## How it Works

The application is built with Python using the Streamlit framework for the user interface. It uses the LangChain library to connect with a local Ollama instance.

1.  **UI**: The user interacts with a simple web interface where they can type a question.
2.  **Model Selection**: On the sidebar, the user can select which Ollama model to use (e.g., `gemma2:9b`, `mistral:7b`).
3.  **Parameters**: The user can adjust the `temperature` (randomness) and `max_tokens` (length) of the response.
4.  **Backend**: When the user asks a question, the application sends a formatted prompt to the selected Ollama LLM.
5.  **Response**: The LLM generates a response, which is then displayed in the UI.

## Prerequisites

Before you begin, ensure you have the following installed:
- [Python 3.8+](https://www.python.org/downloads/)
- [Ollama](https://ollama.com/)

## Setup and Installation

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Create a virtual environment:**
    ```bash
    python -m venv venv
    source venv/bin/activate  # On Windows use `venv\Scripts\activate`
    ```

3.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

4.  **Download Ollama Models:**
    You need to have the models available locally for the application to use. Open your terminal and pull the models from Ollama:
    ```bash
    ollama run gemma2:9b
    ollama run gemma3:4b
    ollama run mistral:7b
    ```
    *Note: The first time you run this, it will download the models, which may take some time.*

5.  **Environment Variables (Optional):**
    This project is configured to use Langsmith for tracking. If you want to use it, create a `.env` file in the root directory and add your Langsmith API key:
    ```
    LANGCHAIN_API_KEY="your_langsmith_api_key"
    ```

## Running the Application

Once the setup is complete, you can run the Streamlit application:

```bash
streamlit run app.py
```

This will start a local web server, and you can access the chatbot in your browser at the URL provided (usually `http://localhost:8501`).
