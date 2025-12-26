
# Vani_AI — Real-Time Indian Language Speech Translator

Vani_AI is a real-time speech-to-speech translation system designed for Indian languages. The system captures live audio input, converts speech to text, translates it into a target Indian language, and synthesizes speech output with low end-to-end latency.

The project focuses on building a practical, API-driven pipeline for multilingual communication rather than a research-grade translation model.

---

## Problem Statement

India’s linguistic diversity often creates communication barriers in public services, travel, and everyday interactions. Vani_AI aims to reduce this gap by enabling real-time spoken conversations across multiple Indian languages using cloud-based speech and translation services.

---

## Key Features

* Real-time speech input from the browser
* Speech-to-speech translation across multiple Indian languages
* Low latency response suitable for conversational use
* Clear audio output in the target language
* Modular architecture separating frontend and backend concerns

---

## Supported Languages

Hindi, Tamil, Telugu, Bengali, Marathi, Punjabi, Urdu, and other commonly spoken Indian languages supported by Google Translation APIs.

---

## System Architecture

### Frontend (React)

* Captures audio input using browser audio APIs
* Sends audio data to the backend for processing
* Receives synthesized speech and plays it in real time

### Backend (Flask)

* Handles audio preprocessing and request orchestration
* Converts speech to text using Google Speech-to-Text API
* Translates text using Google Cloud Translate API
* Converts translated text to speech using Text-to-Speech API
* Sends synthesized audio back to the frontend

---

## Technology Stack

| Layer          | Technology                 |
| -------------- | -------------------------- |
| Frontend       | React, HTML, CSS           |
| Backend        | Flask (Python)             |
| Speech-to-Text | Google Speech-to-Text API  |
| Translation    | Google Cloud Translate API |
| Text-to-Speech | Google Text-to-Speech API  |

---

## Performance Notes

* Average end-to-end latency observed during testing: **~1.5–2 seconds**
* Performance depends on network conditions and Google API response times
* Translation quality is suitable for common conversational phrases

---

## Limitations

* Accuracy may decrease in noisy environments or with strong accents
* Dependent on third-party cloud APIs and their rate limits
* Not optimized for long, continuous conversations
* Requires valid Google Cloud credentials

---

## Setup Instructions

### Prerequisites

* Node.js
* Python 3.8+
* Google Cloud API keys for Speech-to-Text, Translate, and Text-to-Speech

### Clone the Repository

```bash
git clone https://github.com/himanshi-0908/vani_ai.git
cd vani_ai
```

### Frontend Setup

```bash
npm install
npm start
```

### Backend Setup

```bash
pip install -r requirements.txt
python app.py
```

### Environment Variables

Create a `.env` file and add:

```ini
GOOGLE_TRANSLATE_API_KEY=your_key_here
GOOGLE_SPEECH_API_KEY=your_key_here
```

---

## Future Improvements

* Streaming audio support using WebSockets
* Better handling of long-form conversations
* Accent adaptation and noise filtering
* UI improvements and accessibility enhancements



## Contributing

Contributions are welcome.
You can fork the repository, raise issues, or submit pull requests to improve language coverage, performance, or usability.



## License

MIT License



## Author

**Himanshi Rana**

* GitHub: [https://github.com/himanshi-0908](https://github.com/himanshi-0908)
* LinkedIn: *(add your LinkedIn link here)*




