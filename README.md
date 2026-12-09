# Qutin · English Learning and Student Handbook Assistant

[Chinese version](README.zh-CN.md)

Qutin is an undergraduate capstone project. The web app supports account registration, sign-in, and streaming responses from models running locally through Ollama.

- **English Help** explains English grammar and vocabulary, answers questions in English or Chinese, and translates short phrases.
- **Student Handbook** uses retrieval-augmented generation (RAG). It embeds the question with `all-MiniLM-L6-v2`, retrieves the three closest handbook passages with FAISS, and passes them to Qwen2 to generate an answer. The repository includes the text chunks and FAISS index.

## Tech Stack

| Component | Technology |
| --- | --- |
| Frontend | [![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)](https://html.spec.whatwg.org/) [![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)](https://www.w3.org/Style/CSS/) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://tc39.es/ecma262/) [![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com/docs/5.3/) |
| Backend and authentication | [![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/) [![Flask](https://img.shields.io/badge/Flask-222222?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/en/stable/) · Flask-JWT-Extended, bcrypt |
| Database | [![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/) |
| Models and retrieval | [![Ollama](https://img.shields.io/badge/Ollama-222222?style=flat-square&logo=ollama&logoColor=white)](https://ollama.com/) [![Qwen2](https://img.shields.io/badge/Qwen2-6950EF?style=flat-square&logo=qwen&logoColor=white)](https://qwen.ai/blog?id=qwen2) [![Sentence Transformers: all-MiniLM-L6-v2](https://img.shields.io/badge/Sentence_Transformers-all--MiniLM--L6--v2-334155?style=flat-square&logo=huggingface&logoColor=FFD21E)](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) [![FAISS](https://img.shields.io/badge/FAISS-475569?style=flat-square)](https://faiss.ai/) |
| PDF processing | PyMuPDF |

## Run Locally

Install Python 3.12, MySQL, and Ollama. Run the following PowerShell commands from the repository root.

### 1. Install Python dependencies

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install flask flask-cors flask-jwt-extended bcrypt mysql-connector-python ollama sentence-transformers faiss-cpu
```

### 2. Set up MySQL and the Ollama models

Run the [initialization script](init/mysql_init.sql) as an administrator on a fresh local MySQL instance with the `validate_password` component enabled. The script drops and recreates the `EHAHC` database and changes the instance-wide password policy.

```powershell
mysql -u root -p -e "source init/mysql_init.sql"
ollama pull qwen2
ollama create english-help -f init/Modelfile
```

### 3. Start the backend and frontend

Start the backend on port `5000` and the frontend on port `8000` in separate terminals. The backend command converts numeric student IDs to strings for JWT. Sentence Transformers downloads the embedding model on first use.

```powershell
# Terminal 1
.\.venv\Scripts\python.exe -c "from app import app, jwt; jwt.user_identity_loader(str); app.run(port=5000)"
```

```powershell
# Terminal 2
.\.venv\Scripts\python.exe -m http.server 8000 --bind 127.0.0.1 --directory frontend
```

Open `http://127.0.0.1:8000/login.html`, register, and sign in with your numeric student ID. This setup is for local demos.
