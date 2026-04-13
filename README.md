# LlamaChat-Streamlit

### Streamlit Chatbot powered by NVIDIA LLaMA 3 (70B)

An interactive chatbot application built using **Streamlit** and **NVIDIA AI Endpoints**, enabling real-time conversations with the powerful **LLaMA 3 70B Instruct model**. The app maintains session-based chat history and provides a clean chat interface.

---

## Features

* Interactive chat UI using Streamlit
* Powered by NVIDIA LLaMA 3 (70B Instruct)
* Session-based memory (chat history)
* Fast and real-time responses
* API key management using `.env`

---

## Tech Stack

* **Frontend:** Streamlit
* **LLM Backend:** NVIDIA AI Endpoints (ChatNVIDIA)
* **Language:** Python
* **Libraries:** LangChain, dotenv

---

## Project Structure

```
.
├── chatbot.py              # Main Streamlit chatbot app
├── streamlit_frontend.py   # Basic UI demo (optional)
├── backend.ipynb           # Development / experimentation
├── .env                    # API keys (not included in repo)
├── requirements.txt        # Dependencies
```

---

## Setup Instructions

### Clone the Repository

```bash
git clone https://github.com/VISHWAS-dto/LlamaChat-Streamlit/blob/main/chatbot.py
```

---

### Create Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate   # Mac/Linux
.venv\Scripts\activate      # Windows
```

---

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

### Add NVIDIA API Key

Create a `.env` file in the root directory:

```env
NVIDIA_API_KEY=your_api_key_here
```

---

### Run the App

```bash
streamlit run chatbot.py
```

---

## How It Works

* User input is captured via `st.chat_input`
* Messages are stored in `st.session_state`
* Input is sent to the LLM via NVIDIA API
* Response is displayed and appended to chat history

---

## Core Code Example

```python
response = llm.invoke([HumanMessage(content=user_input)])
ai_message = response.content
```

---


## 🤝 Contributing

Contributions are welcome! Feel free to fork the repo and submit a pull request.

---

## 👨‍💻 Author

**Vishwas **
Electrical Engineering, IIT Indore
Interested in AI/ML, LLMs, and Agentic Systems

---
