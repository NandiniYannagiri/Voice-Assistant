# 🎙️ AI Voice Assistant using Python & Ollama

An AI-powered voice assistant built using Python that listens to voice commands, understands user queries, and responds through speech.

This project integrates Speech Recognition, Text-to-Speech, and a locally running Large Language Model (LLM) using Ollama to create an interactive voice assistant.

## 🚀 Features

- **Voice Input:** Accepts user commands through a microphone.
- **Speech Recognition:** Converts spoken words into text using the `SpeechRecognition` library.
- **AI-Powered Responses:** Uses Ollama with the Llama 3.2 model to generate intelligent responses.
- **Text-to-Speech:** Converts AI-generated text responses into speech using `pyttsx3`.
- **Voice Customization:** Supports available system voices, including male and female voices.
- **Local AI Model:** Runs the language model locally through Ollama.
- **Interactive Conversation:** Allows users to communicate with the assistant using natural language.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| SpeechRecognition | Speech-to-text conversion |
| PyAudio | Microphone audio input |
| pyttsx3 | Text-to-speech conversion |
| Ollama | Local LLM execution |
| Llama 3.2 | AI response generation |

## 📋 Prerequisites

Before running this project, make sure you have:

- Python 3.11 or later
- Git
- A working microphone
- Ollama installed on your system
- Llama 3.2 model downloaded

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/NandiniYannagiri/Voice-Assistant.git
```

Navigate into the project directory:

```bash
cd Voice-Assistant
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**

```bash
venv\Scripts\activate
```

### 3. Install Required Libraries

```bash
pip install SpeechRecognition pyttsx3 PyAudio ollama
```

### 4. Install Ollama

Download and install Ollama:

https://ollama.com/download

Verify the installation:

```bash
ollama --version
```

### 5. Download the Llama 3.2 Model

Open your terminal and execute:

```bash
ollama pull llama3.2
```

Verify that the model is available:

```bash
ollama list
```

Make sure Ollama is running before starting the Python application.

## ▶️ Run the Application

Execute the following command:

```bash
python main.py
```

Allow microphone access when prompted.

Start speaking and interact with your AI voice assistant!

## 🔄 How It Works

The voice assistant follows this workflow:

1. **Voice Input:** The user speaks through the microphone.
2. **Speech Recognition:** SpeechRecognition converts audio into text.
3. **AI Processing:** The recognized text is passed to the Llama 3.2 model through Ollama.
4. **Response Generation:** Ollama generates an appropriate response.
5. **Speech Output:** pyttsx3 converts the generated response into speech.
6. **Interaction:** The assistant speaks back to the user.

## 🧠 Architecture

```text
          User
            |
            v
      Microphone Input
            |
            v
    Speech Recognition
            |
            v
       Recognized Text
            |
            v
      Ollama (LLM)
            |
            v
       Llama 3.2
            |
            v
     Generated Response
            |
            v
       pyttsx3 (TTS)
            |
            v
       Voice Output
```

## 📚 Concepts Demonstrated

This project provides practical exposure to:

- Python Programming
- Working with External Libraries
- Speech Recognition
- Text-to-Speech Systems
- Large Language Models (LLMs)
- Local AI Model Integration
- API Communication
- Virtual Environments
- Real-Time User Interaction

## 🔮 Future Enhancements

- Wake-word activation.
- Support for multiple languages.
- Conversation memory.
- Open applications using voice commands.
- Web search integration.
- Weather and real-time information.
- Desktop automation.
- Improved natural-sounding voice output.

## 👩‍💻 Author

**Nandini Yannagiri**

GitHub: [NandiniYannagiri](https://github.com/NandiniYannagiri)

---

⭐ If you find this project useful, consider giving the repository a star!

**Build. Experiment. Learn. Innovate.**
