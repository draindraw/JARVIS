# JARVIS — Voice-Controlled Personal Assistant

JARVIS is a Python-based intelligent voice assistant designed to automate everyday tasks through natural language voice commands.

The assistant integrates speech recognition, text-to-speech, external APIs and browser automation to provide a hands-free interactive experience.

## Features

- Voice-based command recognition and processing.
- Text-to-speech functionality for spoken responses.
- Automated web browsing and website navigation.
- Real-time news retrieval using NewsAPI.
- Voice-controlled music playback through a music catalog.
- Hands-free interaction and task automation.
- Modular architecture for future feature expansion.

## System Architecture

![image alt](https://github.com/draindraw/JARVIS/blob/f543add99f569d5161a439557bc4875c7dc1c07f/Jarvis/draindraw-JARVIS-diagram.png)

The system consists of three major components:

### Voice Interaction Layer

- Captures voice input through the microphone.
- Converts spoken commands into text using speech recognition.
- Provides spoken responses using text-to-speech.

### Command Handling Layer

- Processes recognised voice commands.
- Identifies the requested action.
- Dispatches commands to the appropriate service.
- Retrieves song URLs from the music catalog.

### External Integration Layer

- NewsAPI for real-time news headlines.
- Web browser for website navigation and music playback.
- Speech recognition for voice-to-text conversion.

## How It Works

1. The user provides a voice command through the microphone.
2. The speech recognition module converts audio into text.
3. The command processor identifies the requested action.
4. The appropriate function or external service is triggered.
5. JARVIS performs the requested task and provides spoken feedback where applicable.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| SpeechRecognition | Speech-to-text conversion |
| pyttsx3 | Text-to-speech generation |
| PyAudio | Microphone input |
| NewsAPI | Real-time news retrieval |
| Requests | REST API communication |
| Webbrowser | Browser automation |

## Project Structure

```text
JARVIS/
│
├── main.py              # Voice recognition and command processing
├── musicLibrary.py      # Music catalog and song URLs
├── assets/
│   └── architecture.webp
└── README.md
```

## Installation and Setup

### Prerequisites

- Python 3.x
- Working microphone
- Internet connection
- NewsAPI key

### 1. Clone the Repository

```bash
git clone https://github.com/draindraw/JARVIS.git
cd JARVIS
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\activate
```

On Linux or macOS:

```bash
source .venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install SpeechRecognition pyttsx3 pyaudio requests
```

### 4. Configure NewsAPI

Generate an API key from:

https://newsapi.org/

Configure the API key according to the implementation in `main.py`.

For security, it is recommended to store API credentials in environment variables instead of hardcoding them.

### 5. Run the Application

```bash
python main.py
```

## Example Voice Commands

| Voice Command | Action |
|---|---|
| Open Google | Opens Google in the browser |
| Open YouTube | Opens YouTube |
| Play [song name] | Plays a song from the music catalog |
| News | Retrieves the latest news headlines |

## Key Engineering Concepts

This project demonstrates the practical implementation of:

- Speech recognition and audio processing.
- Text-to-speech synthesis.
- Voice-based command processing.
- REST API integration.
- Browser automation.
- Human-computer interaction.
- Modular software development.
- Intelligent task automation.

## Use Cases

- Personal productivity assistance.
- Hands-free web navigation.
- Voice-controlled entertainment.
- Real-time information retrieval.
- Accessibility through voice interaction.

## Future Enhancements

- LLM integration for conversational intelligence.
- Context-aware natural language understanding.
- Conversational memory and multi-turn interactions.
- Agentic tool calling and autonomous task execution.
- Local LLM integration for offline intelligence.
- Personalised user preferences.
- Desktop application control.
- Graphical user interface.
- Improved speech recognition and error handling.

## Author

**Debtanu Datta**

AI/ML and Generative AI Developer

GitHub: https://github.com/draindraw

