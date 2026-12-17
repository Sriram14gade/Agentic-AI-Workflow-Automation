🤖 AI-Powered PDF Knowledge Assistant

An Intelligent Document Question-Answering System Using RAG, Google Gemini & n8n

📌 Project Overview

The AI-Powered PDF Knowledge Assistant is an intelligent document-based question-answering workflow designed to make information retrieval faster and easier.

Searching through multiple PDF documents manually can be time-consuming, especially when looking for specific information in academic materials, institutional guidelines, or organizational documents.

This project addresses that challenge by combining Retrieval-Augmented Generation (RAG), Google Gemini, and n8n workflow automation.

Users can interact with PDF documents through a chat interface, ask questions in natural language, and receive relevant answers based on the information retrieved from the documents.

Instead of manually searching through hundreds of pages, users can simply ask questions and get context-aware responses.

🎯 Problem Statement

Traditional document searching requires users to:

- Open multiple PDF files.
- Search for specific keywords.
- Read lengthy documents manually.
- Identify relevant information across different files.

This process consumes time and makes information retrieval difficult.

Solution: Build an AI-powered assistant that retrieves relevant document content and generates answers using RAG.

✨ Key Features

- Google Drive Integration: Search and retrieve PDF documents from Google Drive.
- Automated Document Processing: Load and prepare PDF content for indexing.
- Text Chunking: Split large documents into smaller, meaningful sections.
- AI-Powered Embeddings: Generate vector embeddings using Google Gemini.
- Vector Storage: Store document embeddings in a Simple Vector Store.
- Semantic Search: Retrieve relevant document chunks based on query meaning.
- AI Agent: Process user questions and connect them with document retrieval tools.
- Conversational Interface: Ask questions about stored PDF documents using natural language.

🛠️ Technology Stack

Technology| Purpose
n8n| Workflow automation
Google Gemini| AI model and embedding generation
Google Drive| PDF document storage and retrieval
Simple Vector Store| Embedding storage
RAG| Context-aware question answering
AI Agent| Query processing and tool interaction

⚙️ System Architecture

The project follows a document ingestion and retrieval pipeline.

1. Document Ingestion – Google Drive

- Connects to Google Drive.
- Searches for available PDF files and folders.
- Downloads the required documents.

2. Document Processing

- Loads downloaded PDF files.
- Extracts textual information.
- Prepares document content for indexing.

3. Text Splitting

- Divides lengthy documents into smaller chunks.
- Makes information easier to retrieve.
- Prepares content for embedding generation.

4. Embedding Generation – Google Gemini

- Converts text chunks into numerical vector representations.
- Captures semantic relationships between text segments.
- Prepares document data for similarity-based retrieval.

5. Vector Database – Simple Vector Store

- Stores generated embeddings.
- Maintains searchable document representations.
- Retrieves relevant chunks based on user queries.

6. AI Agent – Question Answering

- Receives user questions through the chat interface.
- Uses connected retrieval resources to search document knowledge.
- Processes retrieved information.
- Generates relevant, context-aware answers.

🔄 How It Works

Google Drive
     |
     v
Search & Download PDFs
     |
     v
Document Processing
     |
     v
Text Splitting
     |
     v
Google Gemini Embeddings
     |
     v
Simple Vector Store
     |
     v
User Question (Chat)
     |
     v
AI Agent
     |
     v
Retrieve Relevant Information
     |
     v
Context-Aware AI Response

💬 Example Use Cases

Academic Assistant

- Ask questions about uploaded academic documents.
- Retrieve important syllabus information.
- Find specific topics from study materials.

College Information Assistant

- Search institutional guidelines.
- Retrieve placement-related information.
- Find examination rules and notifications.

Organizational Knowledge Assistant

- Search internal documentation.
- Retrieve relevant information from company PDFs.
- Simplify document-based knowledge access.

🚀 Advantages

- Reduces manual PDF searching.
- Makes information retrieval faster.
- Supports natural-language queries.
- Uses semantic search instead of keyword-only matching.
- Connects external document sources with AI.
- Demonstrates practical RAG implementation.

🔮 Future Enhancements

- Support for multiple document formats.
- Advanced conversational memory.
- More vector database integrations.
- Improved source citations with page references.
- User-specific document collections.
- Authentication and document access control.
- Deployment as a web-based application.

📚 Key Learning Outcomes

Through this project, I explored:

- Retrieval-Augmented Generation (RAG).
- AI Agent and tool integration.
- Document ingestion and processing.
- Text chunking strategies.
- Google Gemini embeddings.
- Vector databases and semantic retrieval.
- n8n workflow automation.
- AI-powered question-answering systems.

🙏 Acknowledgement

This project was explored as part of my Campus Recruitment Training (CRT), where I gained practical exposure to building AI-powered workflows and understanding how Agentic AI and RAG can solve real-world information retrieval problems.

---

Built with curiosity, powered by AI, and driven by continuous learning. 🚀

⭐ If you find this project interesting, consider giving this repository a star!

Technologies: n8n | Google Gemini | RAG | Google Drive | Vector Store | AI Agents
<img width="1157" height="495" alt="image" src="https://github.com/user-attachments/assets/ac54ce20-767e-4b05-b85b-8dab38cbdb32" />
