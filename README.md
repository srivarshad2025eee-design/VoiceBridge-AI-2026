# 🌉 VoiceBridge AI

**Breaking Language Barriers with Artificial Intelligence**

VoiceBridge AI is an AI-powered communication application built using Streamlit and Sarvam AI. It aims to make everyday communication more accessible through AI-powered language processing.

## 🚀 Features

- AI-powered language processing using Sarvam AI.
- Translated text display.
- Download translated messages as text files.
- Simple and user-friendly Streamlit interface.
- Docker support for containerized deployment.

## 🛠️ Technologies Used

- Python
- Streamlit
- Sarvam AI
- Docker
- Docker Compose
- Git and GitHub

## 📁 Project Structure

```text
VoiceBridge/
│
├── .streamlit/
│   └── secrets.toml
├── app.py
├── VoiceBridge.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── .dockerignore
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/srivarshad2025eee-design/VoiceBridge-AI-2026.git
cd VoiceBridge-AI-2026
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure the API key

Create a file named `.streamlit/secrets.toml` and add:

```toml
SARVAM_API_KEY = "your_actual_api_key"
```

Replace the placeholder with your own Sarvam AI API key.

**Important:** Never upload your API key or secrets file to GitHub.

### 4. Run the application

```bash
streamlit run app.py
```

Open the local URL displayed in your terminal.

## 🐳 Run Using Docker

Build and start the application:

```bash
docker compose up --build
```

Open:

```text
http://localhost:8501
```

To stop the application:

```bash
docker compose down
```

## 🔐 Security

API keys and sensitive configuration files are excluded from Git using `.gitignore` and `.dockerignore`.

## 👨‍💻 Project Information

**Project Name:** VoiceBridge AI

**Repository:** [GitHub – VoiceBridge AI](https://github.com/srivarshad2025eee-design/VoiceBridge-AI-2026)

**Built With:** Python, Streamlit, Sarvam AI and Docker

---

*VoiceBridge AI – Making communication more accessible through AI.*