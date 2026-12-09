# Qutin · 英语学习与学生手册助手

[English](README.md)

Qutin 是一个本科毕业设计项目。模型通过 Ollama 在本地运行，网页端支持注册、登录和流式回答。

- **English Help** 解释英语语法和词义，支持中英文提问和短句翻译。
- **Student Handbook** 使用检索增强生成（RAG）。系统用 `all-MiniLM-L6-v2` 将问题转成向量，通过 FAISS 检索最相关的三个手册片段，再交给 Qwen2 生成回答。仓库已包含手册文本分块和 FAISS 索引。

## 技术栈

| 模块 | 技术 |
| --- | --- |
| 前端 | [![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)](https://html.spec.whatwg.org/) [![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)](https://www.w3.org/Style/CSS/) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://tc39.es/ecma262/) [![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com/docs/5.3/) |
| 后端与认证 | [![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/) [![Flask](https://img.shields.io/badge/Flask-222222?style=flat-square&logo=flask&logoColor=white)](https://flask.palletsprojects.com/en/stable/) · Flask-JWT-Extended、bcrypt |
| 数据库 | [![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/) |
| 模型与检索 | [![Ollama](https://img.shields.io/badge/Ollama-222222?style=flat-square&logo=ollama&logoColor=white)](https://ollama.com/) [![Qwen2](https://img.shields.io/badge/Qwen2-6950EF?style=flat-square&logo=qwen&logoColor=white)](https://qwen.ai/blog?id=qwen2) [![Sentence Transformers: all-MiniLM-L6-v2](https://img.shields.io/badge/Sentence_Transformers-all--MiniLM--L6--v2-334155?style=flat-square&logo=huggingface&logoColor=FFD21E)](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) [![FAISS](https://img.shields.io/badge/FAISS-475569?style=flat-square)](https://faiss.ai/) |
| PDF 处理 | PyMuPDF |

## 本地运行

准备 Python 3.12、MySQL 和 Ollama。以下命令在仓库根目录的 PowerShell 中执行。

### 1. 安装 Python 依赖

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install flask flask-cors flask-jwt-extended bcrypt mysql-connector-python ollama sentence-transformers faiss-cpu
```

### 2. 初始化 MySQL 和 Ollama 模型

在启用了 `validate_password` 组件的全新本地 MySQL 实例中，以管理员账号执行 [初始化脚本](init/mysql_init.sql)。脚本会删除并重建 `EHAHC` 数据库，并修改实例的全局密码策略。

```powershell
mysql -u root -p -e "source init/mysql_init.sql"
ollama pull qwen2
ollama create english-help -f init/Modelfile
```

### 3. 启动后端和前端

在两个终端分别启动后端（`5000`）与前端（`8000`）。后端启动命令会把数字学号转换为 JWT 所需的字符串身份。首次加载时，Sentence Transformers 会下载嵌入模型。

```powershell
# 终端一
.\.venv\Scripts\python.exe -c "from app import app, jwt; jwt.user_identity_loader(str); app.run(port=5000)"
```

```powershell
# 终端二
.\.venv\Scripts\python.exe -m http.server 8000 --bind 127.0.0.1 --directory frontend
```

打开 `http://127.0.0.1:8000/login.html`，注册后用数字学号登录。当前配置适用于本地演示。
