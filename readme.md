# LLM Gateway LAB 🤖

A lightweight, multimodal, and highly responsive web interface for interacting with Large Language Models (LLMs) and Image Generation models. Built with **Python (Flask)** on the backend and **Vanilla JavaScript + Tailwind CSS** on the frontend, this project uses **OpenRouter** as a unified gateway to seamlessly switch between different AI providers.

## ✨ Features

* **Multimodal Chat:** Send text and images to Vision-capable models (e.g., Gemini Flash) or generate images using models like DALL-E.
* **Smart Memory Management:** Implements a rolling context window. Once the chat hits a certain threshold (25 messages), the backend automatically triggers a background summarization to prevent token exhaustion and save costs.
* **Modern UI/UX:** Features a Glassmorphic and Neumorphic 3D design, complete with Markdown rendering, syntax highlighting, and an image attachment previewer.
* **Internationalization (i18n):** Automatically detects the user's browser language and adjusts the interface to English (`en-US`) or Portuguese (`pt-BR`).
* **Stateless Architecture:** Designed with DevOps best practices in mind. The conversation state is managed entirely by the client, allowing the Flask backend to remain stateless and easily scalable.

## 🚀 Why OpenRouter?

This project relies on [OpenRouter](https://openrouter.ai/) for its core AI integrations. As a gateway, OpenRouter provides several massive advantages:

1. **Unified API Contract:** You write code once using the standard OpenAI SDK format. Whether you are calling a model from Meta (Llama), Google (Gemini), Anthropic (Claude), or OpenAI, the request and response structures remain exactly the same.
2. **Zero Vendor Lock-in:** You can switch models on the fly directly from the frontend dropdown without changing a single line of backend logic.
3. **Cost Optimization:** It aggregates models from different providers, allowing you to choose the cheapest or fastest endpoints dynamically. It also offers dozens of high-quality, free-tier models perfect for development and study labs.

## 🐳 Quick Start with Docker

The application is fully containerized using a secure, non-root `python:3.12-slim` image. You can get the project up and running with just a few commands.

### 1. Setup the Environment
Create a `.env` file in the root directory and add your OpenRouter API key:
```bash
echo "OPENROUTER_API_KEY=your_api_key_here" > .env
```

### 2. Build the Docker Image
Build the image locally. The `.dockerignore` file ensures that local virtual environments and caches are not copied, keeping the build extremely fast.
```bash
docker build -t llm-gateway .
```

### 3. Run the Container
Start the container in detached mode (`-d`), mapping port `5000`, and passing the environment variables:
```bash
docker run -d -p 5000:5000 --env-file .env --name llm-chat llm-gateway
```

### 4. Access the Application
Open your browser and navigate to:
👉 **http://localhost:5000**

### 🔧 Useful Docker Commands

**View application logs in real-time:**
```bash
docker logs -f llm-chat
```

**Stop the application:**
```bash
docker stop llm-chat
```

**Remove the container (to run a fresh one):**
```bash
docker rm llm-chat
```

---

## 🛠️ Tech Stack

* **Backend:** Python 3.12, Flask, OpenRouter SDK, Requests.
* **Frontend:** HTML5, Tailwind CSS (Typography Plugin), Marked.js (Markdown parsing), DOMPurify (XSS protection).
* **Infrastructure:** Docker.