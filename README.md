
!["Overview"](photo_2025-12-14_16-06-48.jpg)

# Enterprise RAG Chatbot using n8n, Gemini & Pinecone

This project is a **Retrieval-Augmented Generation (RAG) chatbot** built using **n8n** automation workflows.
It automatically ingests documents, generates embeddings, stores them in a vector database, and answers user questions using AI with context-aware retrieval.

> 🚀 This repository serves as a **template for building AI-powered company chatbots**.

---

## 🧠 Architecture Overview

The solution consists of **three main workflows**:

### 1️⃣ Preprocessing Workflow
- Triggered manually or on schedule
- Reads files from Google Drive
- Tracks processed files using Google Sheets
- Downloads and prepares documents for ingestion

### 2️⃣ Uploading to Vector Database
- Loads documents
- Splits text into chunks
- Generates embeddings using **Google Gemini**
- Stores vectors in **Pinecone Vector Database**

### 3️⃣ RAG Chatbot Workflow
- Receives user messages
- Retrieves relevant document chunks from Pinecone
- Uses **Google Gemini Chat Model** to generate accurate answers
- Returns contextual responses based on company data

---

## 🛠️ Tech Stack

- **n8n** – Workflow automation
- **Google Gemini** – Chat model & embeddings
- **Pinecone** – Vector database
- **Google Drive** – Document storage
- **Google Sheets** – Processing tracking
- **RAG (Retrieval-Augmented Generation)** architecture

---

## 📂 Use Cases

- Company internal knowledge base
- Customer support chatbot
- HR & policy assistant
- Product documentation assistant
- AI-powered FAQ systems

---

## ⚠️ Notes

- This project is a **demo/template** and not affiliated with Apple.
- Company data and branding can be easily replaced.
- API keys and credentials should be stored securely using environment variables.

---

## 🚀 Why This Project Matters

This project demonstrates:
- Real-world AI automation
- Practical RAG implementation
- Scalable chatbot architecture
- Freelance-ready AI solution

---

## 📬 Author

Built by **[Osama Reda]**  
AI Automation & Backend Developer  
