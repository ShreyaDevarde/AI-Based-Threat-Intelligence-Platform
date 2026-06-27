# 🛡️ AI-Based Threat Intelligence Platform

An AI-powered Cyber Threat Intelligence Platform that aggregates vulnerability intelligence from multiple trusted cybersecurity sources, stores the data in MongoDB, performs IOC extraction, maps threats using the MITRE ATT&CK framework, and provides an intelligent AI assistant for cybersecurity analysis using Retrieval-Augmented Generation (RAG).

---

# 📌 Project Overview

Modern organizations face thousands of new vulnerabilities every month. Security analysts spend significant time collecting, searching, and analyzing threat intelligence from multiple sources.

This project automates that process by integrating public cybersecurity threat feeds into a centralized platform and enhancing them with Artificial Intelligence.

The platform collects vulnerability data from trusted sources such as:

* National Vulnerability Database (NVD)
* CISA Known Exploited Vulnerabilities (KEV)
* MITRE ATT&CK Framework

It enables analysts to search vulnerabilities, extract Indicators of Compromise (IOCs), analyze attack techniques, and interact with an AI-powered Cyber Security Assistant.

---

## Features

✔ Dashboard showing threat intelligence metrics

✔ Search CVEs

✔ MITRE ATT&CK Explorer

✔ IOC Extraction

✔ Threat Intelligence Reports

✔ AI Cyber Security Assistant

✔ Threat Analysis Dashboard

✔ Interactive Charts

✔ MongoDB Integration

✔ REST APIs using FastAPI
---

# 🏗️ System Architecture

```
                   +------------------------+
                   |     NVD API            |
                   +------------------------+
                              |
                              |
                   +------------------------+
                   |    CISA KEV Feed       |
                   +------------------------+
                              |
                              |
                   +------------------------+
                   |   MITRE ATT&CK         |
                   +------------------------+
                              |
                              ▼
                   +------------------------+
                   | Data Collectors         |
                   +------------------------+
                              |
                              ▼
                   +------------------------+
                   | MongoDB Atlas          |
                   +------------------------+
                              |
                 +------------+------------+
                 |                         |
                 ▼                         ▼
         FastAPI REST API         RAG Knowledge Base
                 |                         |
                 ▼                         ▼
         React Dashboard          FAISS Vector Store
                 |                         |
                 +------------+------------+
                              |
                              ▼
                   AI Cyber Assistant
                    (Groq Llama 3.1)
```

---

## 🛠 Tech Stack

### Frontend

- HTML5
- CSS3
- JavaScript (ES6)
- Bootstrap 5
- Chart.js

### Backend

- Python
- FastAPI
- Uvicorn

### Database

- MongoDB Atlas

### AI & Machine Learning

- Sentence Transformers
- FAISS
- Groq Llama 3.1
- RAG Architecture

### Cybersecurity Intelligence Sources

- NVD API
- MITRE ATT&CK
- CISA KEV

---

# 📂 Project Structure

```text
AI-Based-Threat-Intelligence-Platform
│
├── backend
│   ├── ai_engine
│   ├── database
│   ├── routes
│   ├── app.py
│   ├── config.py
│   ├── database.py
│   ├── seed_data.py
│   ├── utils.py
│   └── requirements.txt
│
├── frontend
│   ├── css
│   ├── js
│   ├── analyzer.html
│   ├── dashboard.html
│   ├── index.html
│   ├── register.html
│   ├── reports.html
│   └── threats.html
│
└── README.md
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/AI-Based-Threat-Intelligence-Platform.git

cd AI-Based-Threat-Intelligence-Platform
```

---

## Backend Setup

```bash
cd backend

python -m venv testenv

testenv\Scripts\activate

pip install -r requirements.txt

python app.py
```

Backend Server:

```
http://localhost:8000
```

API Documentation:

```
http://localhost:8000/docs
```

---

## Frontend Setup

```bash
cd frontend

npm install

npm run dev
```

Frontend:

```
http://localhost:5173
```

---

```text
                    ┌──────────────────────┐
                    │      React Frontend  │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │   FastAPI Backend    │
                    │      (app.py)        │
                    └──────────┬───────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         ▼                     ▼                     ▼
   NVD Collector         MITRE ATT&CK          IOC Extractor
         │                     │                     │
         └──────────────┬──────┴──────────────┬──────┘
                        ▼                     ▼
                 MongoDB Database      AI Knowledge Base
                                              │
                                              ▼
                                  Sentence Transformers
                                              │
                                              ▼
                                       FAISS Vector Store
                                              │
                                              ▼
                                        Groq Llama 3.1
                                              │
                                              ▼
                                   AI Cyber Security Assistant
```

---

# 📈 Future Enhancements

* STIX/TAXII Integration
* Threat Actor Profiling
* Malware Intelligence
* VirusTotal Integration
* PDF Threat Report Analysis
* SIEM Integration
* JWT Authentication
* Role-Based Access Control
* Real-Time Threat Alerts
* Docker Deployment
* Kubernetes Deployment

---

# 🎯 Learning Outcomes

* FastAPI Development
* REST API Design
* MongoDB Atlas
* Threat Intelligence
* Cyber Threat Hunting
* MITRE ATT&CK Framework
* IOC Extraction
* RAG Architecture
* FAISS Vector Search
* Large Language Models
* React Dashboard Development

---

# Screenshots

## Login 

![Login](image.png)

---

## Dashboard

![Dashboard](image-1.png)

---

## Database table 

![Database table](image-2.png)

---

## AI URL Analyzer Result

![AI URL Analyzer Result](image-3.png)

---

## AI Incident Text Classifier Result

![Result](image-4.png)

## Registration Page

![Register page](image-5.png)

## Reports Page with CSV Export
![reports page](image-6.png)

# Github Link:
https://github.com/ShreyaDevarde/AI-Based-Threat-Intelligence-Platform

# Demo Link:
https://drive.google.com/file/d/1iAjrJ-wphofBMX3-y6GVGQZrpFHb-r3t/view

# 📜 License

This project is developed for educational and research purposes.

---

# 👨‍💻 Author

**Shreya Devarde**


Specializing in Artificial Intelligence, Retrieval-Augmented Generation (RAG), Large Language Models (LLMs), FastAPI, React, and Cyber Threat Intelligence.
