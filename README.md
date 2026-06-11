# Bio-Query-
# 🧬 BioQuery – AI-Augmented Genomic Database Query Optimizer with 3D Visualization

<div align="center">

### Transform Natural Language into Genomic Insights

AI-Powered Genomic Database Querying • 3D DNA Visualization • Secure Bioinformatics Platform

</div>

---

## 📖 Overview

BioQuery is an AI-powered bioinformatics platform that enables researchers, students, healthcare professionals, and genomic analysts to interact with genomic databases using natural language instead of complex SQL queries.

The system combines:

* 🤖 Natural Language Processing (NLP)
* 🧠 Google Gemini AI
* 🧬 Genomic Database Management
* 🌐 Interactive 3D DNA Visualization
* 🔒 Enterprise-Level Security

Users can simply ask questions such as:

> "Show me all genes associated with diabetes"

and BioQuery automatically converts the request into optimized SQL queries, retrieves genomic information, and visualizes DNA sequences in an interactive 3D environment.

---

# 🚀 Key Features

### 🤖 AI-Powered Natural Language Queries

Convert human language into SQL automatically.

Example:

Input:

```text
Find genes related to diabetes
```

Generated SQL:

```sql
SELECT * FROM genes
WHERE function LIKE '%diabetes%';
```

---

### 🧬 Genomic Data Exploration

Access genomic information including:

* Organisms
* Genes
* DNA Sequences
* RNA Sequences
* Functional Annotations

without writing a single SQL query.

---

### 🌐 Interactive 3D DNA Visualization

Visualize DNA structures using:

* Three.js
* React Three Fiber
* WebGL

Features:

* DNA Double Helix Rendering
* Zoom
* Rotation
* Base Pair Inspection
* Interactive Exploration

---

### 🎨 Nucleotide Color Coding

| Nucleotide   | Color     |
| ------------ | --------- |
| Adenine (A)  | 🔴 Red    |
| Thymine (T)  | 🔵 Blue   |
| Guanine (G)  | 🟢 Green  |
| Cytosine (C) | 🟡 Yellow |

---

### 🔒 Advanced Security

BioQuery incorporates multiple security layers:

* OTP Authentication
* JWT Authorization
* bcrypt Password Hashing
* Role-Based Access Control (RBAC)
* Session Protection
* SQL Injection Prevention

---

### 📊 Query History Tracking

Maintain records of:

* User Queries
* Generated SQL
* Query Results
* Usage Analytics

---

## 🏗 System Architecture

```text
┌───────────────────────┐
│      Frontend         │
│ React + Tailwind CSS  │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│      Backend          │
│ Node.js + Express     │
└──────────┬────────────┘
           │
           ▼
┌───────────────────────┐
│      AI Layer         │
│ Google Gemini API     │
└──────────┬────────────┘
           │
           ▼
 ┌─────────────────────┐
 │ Genomic Database    │
 │ PostgreSQL          │
 └─────────────────────┘

           +
           
 ┌─────────────────────┐
 │ Authentication DB   │
 │ MongoDB Atlas       │
 └─────────────────────┘
```

---

# 🛠 Technology Stack

## Frontend

* React.js
* Vite
* Tailwind CSS
* Framer Motion
* React Three Fiber
* Three.js

## Backend

* Node.js
* Express.js

## Databases

### MongoDB Atlas

Stores:

* Users
* OTP Records
* Query History

### PostgreSQL (Supabase)

Stores:

* Organisms
* Genes
* Sequences
* Annotations

## AI Services

* Google Gemini API

## Authentication

* JWT
* bcrypt
* Nodemailer OTP

---

# 📂 Project Structure

```bash
BioQuery/
│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   ├── visualizer/
│   └── services/
│
├── backend/
│   ├── controllers/
│   ├── middleware/
│   ├── routes/
│   ├── models/
│   ├── services/
│   └── utils/
│
├── database/
│   ├── genomic_schema.sql
│   └── seed_data.sql
│
├── docs/
│
├── screenshots/
│
└── README.md
```

---

# ⚙️ Installation

## Clone Repository

```bash
git clone https://github.com/yourusername/BioQuery.git

cd BioQuery
```

---

## Install Frontend

```bash
cd frontend

npm install

npm run dev
```

---

## Install Backend

```bash
cd backend

npm install

npm run dev
```

---

# 🔑 Environment Variables

Create a `.env` file:

```env
# Gemini
GEMINI_API_KEY=

# MongoDB
MONGODB_URI=

# Supabase
SUPABASE_URL=
SUPABASE_KEY=

# JWT
JWT_SECRET=

# OTP Mail
EMAIL_USER=
EMAIL_PASS=
```

---

# 🧬 Sample Queries

```text
Show all genes related to diabetes

Find DNA sequences longer than 1000 base pairs

List genes associated with cancer

Display all sequences belonging to Homo sapiens

Show organisms classified under mammals
```

---

# 📈 Performance Results

| Metric                      | Result  |
| --------------------------- | ------- |
| SQL Generation Accuracy     | 97%     |
| Semantic Accuracy           | 95%     |
| Average Query Response      | 1.2 sec |
| DNA Visualization Load Time | 0.8 sec |
| Authentication Success      | 100%    |
| Concurrent Users Supported  | 50+     |

---

# 🔒 Security Features

### Authentication Workflow

```text
User Login
     │
     ▼
Password Verification
     │
     ▼
OTP Generation
     │
     ▼
Email Verification
     │
     ▼
JWT Token Issued
     │
     ▼
Secure Access Granted
```

---

# 📊 Future Enhancements

### Short-Term Goals

* NCBI Integration
* UniProt Integration
* Mobile Application
* Advanced Query Support
* Protein Structure Visualization

### Long-Term Vision

* AI Query Suggestions
* Genomic Variant Analysis
* BLAST Integration
* ClustalW Integration
* Federated Genomic Search
* Collaborative Research Workspace

---

# 🎯 Applications

### Research

* Genomic Analysis
* Gene Discovery
* Biological Data Exploration

### Education

* Bioinformatics Learning
* DNA Structure Visualization
* Interactive Genomics Education

### Healthcare

* Disease Research
* Clinical Genomics
* Precision Medicine

---

# 👨‍💻 Authors

### R Abhi

Information Science & Engineering
R.V. College of Engineering

### Pavan P S

Information Science & Engineering
R.V. College of Engineering

### Ashwini K B

Associate Professor
Information Science & Engineering
R.V. College of Engineering

---

# 📜 Research Paper

**BioQuery: AI-Augmented Genomic Database Query Optimizer with 3D Visualization**

This project is based on the research work focusing on:

* Natural Language to SQL Translation
* Genomic Database Optimization
* Interactive DNA Visualization
* Secure Bioinformatics Systems
* AI-Augmented Data Exploration

---

# ⭐ Support

If you found this project useful:

⭐ Star the repository

🍴 Fork the project

🧬 Contribute to BioQuery

📢 Share with the bioinformatics community

---

<div align="center">

Built with ❤️ for Bioinformatics, Genomics and AI Research

</div>
