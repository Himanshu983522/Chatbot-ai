# GAMA AI – Intelligent Chatbot System

GAMA AI is a modern, lightweight, and responsive conversational AI chatbot built using **Flask (Python)** for the backend and **HTML/CSS/JavaScript** for the frontend.  
The chatbot provides real-time AI responses and also supports file-based query analysis for PDFs, text files, and images.

This project was developed collaboratively by **Aditi Raj and Himanshu Singh** as part of a practical AI application initiative.

---

## 🚀 Features

### 🔹 **Real-Time Chat**
- Supports multi-turn (context-aware) conversation.
- Smooth UI chat bubbles and typing animations.

### 🔹 **File Upload & Analysis**
- Upload **PDF**, **text**, or **image** files.
- Chatbot extracts content and produces summaries, answers, or insights.

### 🔹 **Chat History Panel**
- Automatically stores previous chats.
- Option to rename chats for better organization.

### 🔹 **Theme Switching**
- Three UI modes:
  - **Light Mode**
  - **Dark Mode**
  - **Robotic / Neon Mode**

### 🔹 **Modern Frontend UI**
- Fully responsive design
- Sidebar navigation
- Smooth animations and transitions

### 🔹 **Secure Backend**
- API keys stored using **environment variables (.env)**.
- Flask API handles:
  - message processing  
  - file extraction  
  - model integration  
  - session handling  

---

## 🛠️ Tech Stack

### **Frontend**
- HTML5  
- CSS3 (responsive and animated UI)
- Vanilla JavaScript  

### **Backend**
- Python 3.x  
- Flask Framework  

### **AI Model**
- GAMA AI (Gemini API backend)  
- Prompt engineering for context preservation and file summarization  

### **Tools**
- VS Code
- Git & GitHub
- Python libraries for:
  - PDF extraction  
  - Text cleaning  
  - Image handling (OCR optional)

---

## 📌 Project Architecture

The GAMA AI Chatbot follows a clean, modular architecture that separates the frontend, backend, AI layer, file-processing pipeline, and session/state management. Each component works together to deliver real-time conversational responses and file-based analysis.

---

### **1️⃣ Frontend Layer (HTML/CSS/JavaScript)**  
Responsible for user interaction and UI rendering.

- Displays chat interface, login page, and sidebar
- Handles message input and file uploads
- Renders AI responses in real time
- Manages themes (Light / Dark / Robotic)
- Stores chat history locally for user convenience

---

### **2️⃣ Backend Layer (Flask – Python)**  
Acts as the core engine that processes requests and connects the UI to the AI model.

- Exposes REST API endpoints for:
  - `/chat`
  - `/upload`
  - `/rename`
  - `/download`
- Handles message validation, file parsing, and error responses
- Manages environment variables and API keys securely using `.env`
- Implements retry logic and timeouts for reliable AI communication

---

### **3️⃣ AI Integration Layer (GAMA AI – Gemini API)**  
Handles all communication with the Generative AI model.

- Processes prompts for conversation and file analysis
- Supports multi-turn dialogue with context preservation
- Uses custom prompt templates for summarization, extraction, and structured responses
- Converts model output into JSON for frontend rendering
- Ensures safe and optimized token usage

---

### **4️⃣ File Processing & Analysis Pipeline**  
Enables users to upload files for intelligent analysis.

- Accepts PDF, text, and image files
- Extracts text content using:
  - PDF readers
  - Plain text parsers
  - OCR (optional for images)
- Chunking and cleaning of extracted text
- Sends relevant content to AI model for:
  - Summaries
  - Q&A
  - Keyword extraction
  - Explanation or insights
- Returns formatted results back to the frontend

---

### **5️⃣ Session & State Management**  
Ensures smooth multi-turn interaction and user experience.

- Maintains lightweight session context on the frontend
- Stores chat titles and history in localStorage
- Sends relevant context to backend before each message
- Manages theme preference persistence
- Ensures each chat remains isolated and organized for the user

---





