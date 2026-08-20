# 🚀 BioAstra Navigator | NASA Space Apps Challenge

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![React](https://img.shields.io/badge/React-19.0-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178C6?logo=typescript&logoColor=white)
![Express](https://img.shields.io/badge/Express-5.0-000000?logo=express&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o--mini-412991?logo=openai&logoColor=white)
![Pinecone](https://img.shields.io/badge/VectorDB-Pinecone-green)

**BioAstra Navigator** is an AI-powered Knowledge Graph & RAG (Retrieval-Augmented Generation) platform designed to democratize access to **NASA’s Biological and Space Science Research**. Built during the **NASA International Space Apps Challenge**, it transforms complex space biology data into interactive, query-focused knowledge networks and educational simulations.

---

## Problem and Solution

* **The Problem:** NASA’s bioscience datasets and research publications contain immense value, but navigating through dense academic papers can be overwhelming for researchers, students, and space enthusiasts.
* **The Solution:** **BioAstra** combines **Vector Search (Pinecone)** with **Structured Knowledge Graph Extraction (GraphRAG)** and interactive UI visualization (**Cytoscape.js**) to allow users to ask natural-language questions and visually explore interconnected biological insights in real-time.

---

## Key Features

- **Query-Focused GraphRAG:** Dynamically extracts entities (nodes) and relationships (edges) tailored specifically to the user's search query using OpenAI's structured outputs.
- **Vector Search Retrieval:** Leverages Pinecone and ChromaDB with LangChain text splitting to fetch the most contextually relevant NASA research fragments.
- **Interactive Graph Visualization:** Renders interactive, zoomable Knowledge Graphs using Cytoscape.js for intuitive data exploration.
- **Gamified Exploration & Space Quiz:** Features a guided mission module designed to engage students with space biology concepts through interactive hints and quizzes.

---

## Tech Stack

### **Frontend**
* **Framework:** React 19, React Router DOM v7, Vite
* **Graph Visualization:** Cytoscape.js
* **Styling:** TailwindCSS v4, Custom Space Glassmorphism CSS
* **HTTP & Audio:** Axios, Lucide React, `use-sound`

### **Backend**
* **Runtime & Language:** Node.js, TypeScript, Express 5
* **LLM & Orchestration:** OpenAI API (`gpt-4o-mini` with JSON Schema validation), LangChain
* **Vector Databases:** Pinecone Vector DB, ChromaDB
* **Data Validation:** Zod Schema Parser

---

## Architecture Flow

```
[ User Query ] ──► [ React 19 Frontend ]
                           │
                           ▼
                  [ Express API Gateway ]
                           │
             ┌─────────────┴─────────────┐
             ▼                           ▼
  [ Pinecone Vector Search ]    [ LLM Knowledge Extractor ]
    (Retrieves Top Chunks)         (OpenAI Structured Output)
             │                           │
             └─────────────┬─────────────┘
                           ▼
            [ Cytoscape.js Graph Engine ]
             (Interactive UI Visualization)
```

---

## Getting Started

### Prerequisites
* Node.js (v18+)
* OpenAI API Key & Pinecone API Key

### 1. Clone & Install Dependencies
```bash
# Clone the repository
git clone https://github.com/gabicoppo/nasa-space-apps.git
cd nasa-space-apps

# Install Backend
cd backend
npm install

# Install Frontend
cd ../frontend
npm install
```

### 2. Environment Setup
Create a `.env` file in the `backend` directory:
```env
PORT=5000
OPENAI_API_KEY=your_openai_api_key
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_INDEX_NAME=your_index_name
```

### 3. Run the Application
```bash
# Terminal 1: Backend
cd backend
npm run dev

# Terminal 2: Frontend
cd frontend
npm run dev
```

---

## Author and Project Context

Developed as part of the **NASA International Space Apps Challenge**. Created with a focus on modern AI engineering, clean code architecture, and interactive user experience.
