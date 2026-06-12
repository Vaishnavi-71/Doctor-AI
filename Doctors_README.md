# Doctor AI Agent

This notebook creates a simple AI doctor-style conversational agent using LangChain, LangGraph memory, and Google Gemini.

## Project Overview

The Doctor AI Agent interacts with a user like a clinic assistant. It asks the user's name, asks a few health-related questions one at a time, gives constructive responses, and then provides a possible diagnosis-style response.

## Features

- Gemini-powered conversational agent
- Custom doctor role prompt
- Asks one question at a time
- Uses memory checkpointing
- Maintains a conversation thread with `uuid7`
- Command-line chat loop
- Stops when the user types `End`

## Technologies Used

- Python
- LangChain
- LangGraph
- Google Gemini
- Google Colab userdata
- uuid-extensions

## Installation

Run these commands:

```bash
pip install -U langchain
pip install -U langchain-google-genai
pip install uuid7
```

You may also need:

```bash
pip install uuid-extensions
```

## API Key Required

The notebook uses Gemini:

```python
ChatGoogleGenerativeAI(
    model="gemini-2.5-flash",
    google_api_key=userdata.get("YOUR_GEMINI_API_KEY")
)
```

Store your Gemini API key in Google Colab userdata.

## How It Works

1. The notebook creates a Gemini LLM object.
2. A doctor-style system prompt is defined.
3. The agent is created using `create_agent()`.
4. `InMemorySaver()` stores conversation state.
5. The user enters their name first.
6. The agent continues the conversation until the user types `End`.

## Example Flow

```text
Doc Agent: Hello! I'm here to treat you.
To start, please enter your name: Vaishnavi
Doc Agent: Nice to meet you. What symptoms are you experiencing?
```

## Folder Structure

```text
Doctors.ipynb
README.md
```

## Safety Note

This project is only for learning how AI agents work. It should not be used as a real medical diagnosis system. For real symptoms or emergencies, users should consult a qualified doctor.

## Future Improvements

- Add symptom severity classification
- Add medical disclaimer in every response
- Add emergency warning detection
- Add patient history storage
- Add Streamlit interface
- Add report upload and analysis
