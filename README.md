# ⚖️ MIZAN — Your Financial Passport

<p align="center">
  <strong>Making financial visibility accessible to every merchant.</strong>
  <br />
  A smarter way to manage, understand, and showcase small business finances.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17-orange?style=for-the-badge&logo=openjdk" />
  <img src="https://img.shields.io/badge/Spring%20Boot-Backend-6DB33F?style=for-the-badge&logo=springboot" />
  <img src="https://img.shields.io/badge/Angular-Frontend-DD0031?style=for-the-badge&logo=angular" />
  <img src="https://img.shields.io/badge/Python-FastAPI-009688?style=for-the-badge&logo=fastapi" />
  <img src="https://img.shields.io/badge/MariaDB-Database-003545?style=for-the-badge&logo=mariadb" />
</p>

---

## 🌍 About MIZAN

Many small merchants, artisans, and independent workers operate without access to clear financial management tools or structured financial information.

**MIZAN** aims to change that.

MIZAN is a financial management and decision-support platform that transforms everyday business transactions into meaningful financial insights and a shareable **Digital Financial Passport**.

Our goal is to help small business owners understand their financial situation, make better decisions, and improve the visibility of their economic activity.

---

## 📸 Application Preview

### Landing Page
![MIZAN Landing Page](docs/screenshots/landingpage.png)

### Dashboard
![MIZAN Dashboard](docs/screenshots/dashboard.png)

### Transactions Management
![Transactions](docs/screenshots/transactions.png)

### AI Financial Assistant
![AI Assistant](docs/screenshots/ai_assistant.png)

### Financial Passport
![Financial Passport](docs/screenshots/financial-passport.png)

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 📊 Financial Dashboard | Track revenue, expenses, and net cash flow. |
| 💳 Transaction Management | Record and organize business transactions. |
| 📈 Financial Analytics | Compare periods and understand expense distribution. |
| 🤖 AI Financial Monitor | Identify financial patterns and receive contextual insights. |
| 💬 AI Financial Assistant | Ask questions and explore hypothetical financial scenarios. |
| 📄 Digital Financial Passport | Generate a structured four-page financial PDF. |
| 🔗 Secure Sharing | Share financial information through supported sharing methods. |
| 🧾 Transaction Provenance | Distinguish between declared and justified transactions. |

---

## ⚙️ How MIZAN Works

MIZAN combines deterministic financial calculations with AI-powered interpretation.

**1. Data Collection**

Business owners record their revenue, expenses, and supporting documents.

**2. Financial Processing**

The financial engine processes recorded transactions and calculates key indicators.

**3. AI Interpretation**

The AI service analyzes validated financial context and provides explanations, insights, and possible actions.

**4. Financial Passport Generation**

MIZAN generates a structured PDF summarizing the merchant's financial activity.

**5. Secure Sharing**

The merchant can share the generated passport with potential partners or financial institutions.

### 🧠 Deterministic Calculations + AI

One of MIZAN's core principles is the separation between financial calculations and AI interpretation.

- **Code calculates:** Revenue, expenses, cash flow, category breakdowns, and financial indicators are calculated deterministically.
- **AI interprets:** AI helps explain financial patterns, identify potential issues, and answer questions.
- **Humans validate:** AI suggestions do not automatically become recorded financial transactions.

This approach keeps financial figures traceable and avoids relying on AI to invent or calculate monetary values.

---

## 🏗️ System Architecture

```text
                    ┌──────────────────────┐
                    │     Angular App      │
                    │      Frontend        │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │     Spring Boot      │
                    │      Backend API     │
                    └──────┬────────┬──────┘
                           │        │
                 ┌─────────▼──┐  ┌──▼──────────────┐
                 │  MariaDB   │  │  FastAPI        │
                 │  Database  │  │  AI Service     │
                 └────────────┘  └────────┬────────┘
                                          │
                                  ┌───────▼────────┐
                                  │  Groq / Gemini │
                                  │  AI Providers  │
                                  └────────────────┘
```

### Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Angular, TypeScript |
| Backend | Java 17, Spring Boot |
| Database | MariaDB / MySQL |
| AI Microservice | Python, FastAPI |
| AI Providers | Groq, Google Gemini |
| Authentication | Spring Security, JWT |
| Financial Data | Integer millimes |
| Document Generation | PDF |

---

## 📁 Project Structure

```text
HackathonFinAll/
│
├── backend/
│   ├── src/
│   ├── pom.xml
│   └── mvnw
│
├── ai-service/
│   ├── app/
│   ├── tests/
│   ├── fixtures/
│   └── requirements.txt
│
├── frontend/
│   └── mizan-frontend/
│
├── mizan_schema.sql
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Make sure you have installed:

- Java 17
- Node.js and npm
- Python 3.11+
- MariaDB or MySQL
- Git

### 1. Clone the repository

```bash
git clone https://github.com/isslemmm/HackathonFinAll.git
cd HackathonFinAll
```

### 2. Configure the database

Start your MariaDB/MySQL server and create the `mizan` database.

Import `mizan_schema.sql` if the schema has not already been initialized.

Configure the backend environment variables:

```env
DB_URL=jdbc:mariadb://localhost:3306/mizan
DB_USER=your_database_user
DB_PASSWORD=your_database_password
JWT_SECRET=your_base64_encoded_secret
```

The JWT secret must be Base64-encoded and contain at least 32 bytes.

### 3. Run the Backend

```powershell
cd backend

.\mvnw.cmd spring-boot:run
```

Backend: `http://localhost:8081`

### 4. Run the AI Service

```powershell
cd ai-service

python -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install -r requirements.txt

$env:LLM_PROVIDER = "none"

python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --no-proxy-headers
```

AI health check: `http://127.0.0.1:8000/healthz`

> **Optional:** Configure a Groq or Gemini API key in `ai-service/.env` to enable provider-based interpretations.

### 5. Run the Frontend

```powershell
cd frontend/mizan-frontend

npm install
npm start
```

Frontend: `http://localhost:4200`

---

## 🔐 Financial Data Principles

MIZAN follows three fundamental principles:

| Principle | Meaning |
|---|---|
| 🤝 AI proposes, humans validate | AI suggestions require human validation. |
| 🧮 Code calculates, AI interprets | Financial calculations remain deterministic. |
| ✅ Nothing is saved without confirmation | Proposed financial entries require user confirmation. |

Additional data rules:

- All monetary values are stored as integer millimes.
- `1 TND = 1,000 millimes`.
- Transactions have `DECLAREE` or `JUSTIFIEE` provenance.
- Financial reports reflect recorded activity, not assumed balances or profits.

---

## 🔒 Security & Privacy

- JWT-based authentication.
- Business-level data authorization.
- Password hashing.
- Server-side financial context aggregation.
- Controlled access to shared financial passports.
- Limited financial information sent to AI providers.

---

## 👥 Team

Developed by the **MIZAN team** as part of a hackathon project.

<!-- Add your teammates and their GitHub profiles here. -->

---

## ⚠️ Disclaimer

MIZAN is a financial management and decision-support platform.

The Digital Financial Passport summarizes recorded financial activity and supporting documentation. It is not a credit score, a guarantee of solvency, or an automatic credit approval decision.

---

<p align="center">
  <strong>MIZAN</strong>
  <br />
  Turning financial data into opportunities.
</p>
