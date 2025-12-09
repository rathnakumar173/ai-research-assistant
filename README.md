# 🧠 AI Research Assistant
### Spring Boot Backend + Chrome Extension + Gemini API

An AI-powered research assistant that helps users **quickly understand web content**.

By selecting any paragraph on a webpage, users can instantly:
- ✂️ **Summarize** the content into a clear explanation
- 📚 **Get suggestions** for related topics and further reading

The system uses a **Chrome extension** connected to a **Spring Boot REST API**, which integrates with **Google Gemini API** to process and return intelligent responses.

---

## 🚀 Features

- 🔹 Select any text on a webpage and summarize it instantly
- 🔹 Get related topic suggestions for deeper research
- 🔹 Chrome extension with simple and clean UI
- 🔹 Spring Boot REST API backend
- 🔹 Gemini API integration for AI text processing

---

## 🏗️ System Architecture

```text
---


## 📸 Project Screenshot

Below is the AI Research Assistant Chrome extension summarizing selected content from a webpage.

![AI Research Assistant Screenshot](./assets/Project.png)

Chrome Extension  ->  Spring Boot Backend  ->  Gemini API
(selected text)       (REST API service)      (LLM Model)

Flow:

User selects text on a web page

Chrome extension sends text + operation to backend

Backend builds prompt and calls Gemini API

Gemini response is parsed and returned

Result is displayed in the Chrome extension UI

🛠 Tech Stack
Backend

Java

Spring Boot

Spring Web / WebFlux (WebClient)

Lombok

Jackson

Maven

Chrome Extension

JavaScript

HTML / CSS

Chrome Extension APIs

Project Structure
ai-research-assistant/
 ├── backend/
 │   ├── src/main/java/com/research/assistant/
 │   │   ├── ResearchAssistantApplication.java
 │   │   ├── ResearchController.java
 │   │   ├── ResearchService.java
 │   │   ├── ResearchRequest.java
 │   │   └── GeminiResponse.java
 │   └── src/main/resources/
 │       └── application.properties
 └── chrome-extension/
     ├── manifest.json
     ├── popup.html / sidebar.html
     ├── popup.js / contentScript.js
     └── styles.css

⚙️ Backend Setup and Run
Prerequisites

JDK 17 or above

Maven

Gemini API key

Configuration

Update backend/src/main/resources/application.properties:

gemini.api.url=https://generativelanguage.googleapis.com/v1beta/models/gemini-1.5-flash:generateContent?key=
gemini.api.key=YOUR_GEMINI_API_KEY
server.port=8080

⚠️ Do NOT commit your real API key to GitHub.

Run the Backend
cd backend
mvn clean install
mvn spring-boot:run


Backend will run at:

http://localhost:8080/api/research/process

📡 API Endpoint
POST /api/research/process

Request Body

{
  "content": "Selected text from the webpage",
  "operation": "summarize"
}


Operation types

summarize – returns a concise summary

suggest – returns related topics and reading suggestions

🧩 Chrome Extension Setup

Open Chrome and go to chrome://extensions

Enable Developer Mode

Click Load unpacked

Select the chrome-extension folder

Extension will appear in the toolbar or side panel

🔐 Security Notes

❌ Do not expose Gemini API key in extension files

✅ Keep API key only in backend configuration

✅ Use environment variables or local properties for secrets

🧠 What I Learned

Integrating AI (Gemini) with Spring Boot

Designing REST APIs for AI services

Using WebClient for external API calls

Parsing complex JSON responses

Building and integrating Chrome extensions

Handling CORS between frontend and backend

👤 Author

Rathnakumar P
AI Research Assistant – Spring Boot & Chrome Extension

GitHub: https://github.com/rathnakumar173/ai-research-assistant.git
