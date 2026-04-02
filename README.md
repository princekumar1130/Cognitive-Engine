# 🧠 Neural Interface — Intelligent Web Chatbot

A modern, self-learning chatbot built using **Python (Flask)** with a premium frontend interface.
This chatbot can answer queries from a local database, fetch knowledge from external sources, and continuously improve over time.

---

## 🚀 Live Demo

👉 https://cognitive-engine.onrender.com/

---

## ✨ Features

* 💬 **Modern Chat UI** (Pure HTML, CSS, JS — no frameworks)
* 🧠 **Database-based Answers** (Instant responses for known queries)
* 🌐 **Wikipedia Integration** (Fetches accurate summaries)
* 🔍 **Web Search Fallback** (Handles unknown queries)
* 📚 **Self-Learning System** (Stores new answers automatically)
* ⚡ **Fast & Lightweight Backend (Flask)**
* 📱 **Responsive Design (Mobile + Desktop)**

---

## 🛠️ Tech Stack

### Backend

* Python
* Flask
* SQLite

### Frontend

* HTML5
* CSS3 (Custom UI, no frameworks)
* JavaScript (Fetch API)

### External Tools

* Wikipedia API
* Web Scraping (BeautifulSoup)

---

## 📁 Project Structure

```
chatbot/
│
├── app.py                # Main Flask application
├── database.db          # SQLite database
├── scraper.py           # Web scraping logic
├── wiki_search.py       # Wikipedia integration
├── requirements.txt     # Dependencies
├── Procfile             # Deployment config
│
└── templates/
    └── index.html       # Frontend UI
```

---

## ⚙️ How It Works

1. User sends a question via the UI
2. System checks:

   * 📌 Database (fastest)
   * 📖 Wikipedia (reliable knowledge)
   * 🌐 Web search (fallback)
3. If new answer is found:

   * It gets stored in the database
   * Next time → instant response

---


## 🧠 Future Improvements

* AI semantic search (NLP-based matching)
* Voice input/output 🎤
* Multi-language support 🌐
* Admin dashboard for managing knowledge
* Integration with APIs (OpenAI, etc.)

---

## 👨‍💻 Author

**Prince Kumar**
B.Tech AI & Data Science Student
Poornima University, Jaipur

---

## ⭐ Support

If you like this project, consider giving it a ⭐ on GitHub!

---
