# 🧠 Azure AI Language Studio

A Flask-based web application powered by **Azure AI Language Service** that demonstrates multiple Natural Language Processing (NLP) capabilities in a single interface.

## ✨ Features

- 🌍 Language Detection
- 🔒 Personally Identifiable Information (PII) Detection & Redaction
- 📝 Abstractive Text Summarization

---

## 🛠️ Tech Stack

### Frontend
- HTML5
- CSS3
- JavaScript

### Backend
- Python
- Flask

### Azure Services
- Azure AI Language Service
- Azure AI Text Analytics SDK

---

### Configure Environment Variables

Create a `.env` file and add:

```env
AZURE_LANGUAGE_ENDPOINT=YOUR_ENDPOINT
AZURE_LANGUAGE_KEY=YOUR_API_KEY
```

### Run the application

```bash
python app.py
```

Open:

```
http://127.0.0.1:5000
```

---

# 📸 Screenshots

## 🏠 Home Page

![Home](screenshots/home.png)

---

## 🌍 Language Detection

![Language Detection](screenshots/language.png)

---

## 🔒 PII Detection & Redaction

![PII Detection](screenshots/pii.png)

---

## 📝 Original Input

![Summary Input](screenshots/summary-input.png)

---

## 📝 AI Generated Summary

![Summary Output](screenshots/summary-output.png)

---

## 📄 License

This project is developed for educational and learning purposes.
