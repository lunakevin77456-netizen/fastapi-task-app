# fastapi-task-app
A simple, single-file 4-page Task Manager web app built with FastAPI, Python, and Jinja2.
# ✔ Sample Task App (FastAPI)

A lightweight, single-file 4-page web application built with **FastAPI** and **Python 3**. It features page navigation, an interactive task manager (add, complete, delete), and a contact form using in-memory storage.

## 🚀 Features
* **4 Pages:** Home (`/`), Tasks (`/tasks`), About (`/about`), and Contact (`/contact`).
* **Task Management:** Add new tasks, toggle completion status, and delete tasks.
* **Contact Form:** Submit messages and view them in an in-memory inbox.
* **Zero Database Setup:** Runs out of the box using Python lists in memory.
* **Auto API Docs:** Interactive Swagger UI available at `/docs`.

## 🛠️ Tech Stack
* **Backend:** FastAPI, Uvicorn
* **Templating:** Jinja2
* **Language:** Python 3.8+

## 📦 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd YOUR-REPO-NAME
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application:**
   ```bash
   uvicorn main:app --reload
   ```
   *(Alternatively, run `python main.py`)*

4. **Open in browser:**
   Visit `http://127.0.0.1:8000`
