# 🤖 Rule-Based AI Chatbot

A simple **Rule-Based AI Chatbot** built with Python as part of the DecodeLabs Artificial Intelligence Industrial Training Program.

This project demonstrates the fundamentals of AI decision-making using **predefined rules, input sanitization, dictionary-based response mapping, conditional logic, and continuous interaction loops**.

> **Project 1 — Rule-Based AI Chatbot**
> Artificial Intelligence | DecodeLabs Industrial Training Kit — Batch 2026

---

## 📌 Project Overview

This chatbot simulates basic human-computer interaction through a deterministic rule-based system.

Unlike machine learning or generative AI systems, the chatbot does not train on a dataset or generate new responses. Instead, it matches the user's input against predefined rules and returns the corresponding response.

The project focuses on understanding the **logic layer behind an AI system** before moving toward more advanced machine learning and generative AI concepts.

---

## 🎯 Objectives

The main objectives of this project are to:

* Understand basic AI decision-making logic
* Implement a continuous chatbot interaction loop
* Handle predefined user inputs
* Sanitize and normalize user input
* Use dictionaries for efficient response lookup
* Implement fallback responses for unknown inputs
* Handle greetings and exit commands
* Practice Python control flow and data structures

---

## ⚙️ How It Works

The chatbot follows a simple **Input → Process → Output** architecture.

```text
             ┌─────────────────┐
             │   User Input    │
             └────────┬────────┘
                      ↓
             ┌─────────────────┐
             │   Sanitization  │
             │ lower() / strip()│
             └────────┬────────┘
                      ↓
             ┌─────────────────┐
             │  Intent / Rule  │
             │     Matching    │
             └────────┬────────┘
                      ↓
              ┌───────────────┐
              │ Rule Matched? │
              └───────┬───────┘
                 Yes  │  No
                      ↓
          ┌───────────┴───────────┐
          ↓                       ↓
   ┌──────────────┐       ┌──────────────┐
   │   Response   │       │   Fallback   │
   └──────────────┘       └──────────────┘
          │                       │
          └───────────┬───────────┘
                      ↓
             ┌─────────────────┐
             │ Continue Chat?  │
             └────────┬────────┘
                      ↓
                 Repeat Loop
```

---

## ✨ Features

### 1. Input Sanitization

User input is normalized before processing.

For example:

```text
"  HELLO  "
```

becomes:

```text
"hello"
```

using Python string methods such as:

```python
.lower()
.strip()
```

### 2. Predefined Responses

The chatbot uses a dictionary-based knowledge base to map inputs to responses.

Example:

```python
responses = {
    "hello": "Hi! How can I help you?",
    "thanks": "You're welcome!",
    "bye": "Goodbye!"
}
```

### 3. Intent Handling

The chatbot supports multiple predefined intents such as:

* Greetings
* Farewell
* Help
* Gratitude
* Bot information
* General conversation

### 4. Fallback Response

If the chatbot does not recognize the input, it provides a default response instead of crashing.

Example:

```text
You: Tell me about quantum physics

Bot: Sorry, I don't understand that yet.
```

### 5. Continuous Conversation

The chatbot runs inside a `while` loop and continues interacting with the user until an exit command is provided.

### 6. Exit Commands

The user can terminate the chatbot using commands such as:

```text
exit
bye
quit
```

---

## 🛠️ Tech Stack

* **Python 3**
* **Dictionaries**
* **Conditional Logic**
* **While Loops**
* **String Processing**
* **VS Code**
* **Git & GitHub**

---

## 📂 Project Structure

```text
rule-based-ai-chatbot/
│
├── chatbot.py
├── README.md
├── requirements.txt
└── .gitignore
```

If additional modules are introduced during development:

```text
rule-based-ai-chatbot/
│
├── chatbot.py
├── responses.py
├── utils.py
├── chat_history.txt
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/rule-based-ai-chatbot.git
```

### 2. Navigate to the Project

```bash
cd rule-based-ai-chatbot
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Virtual Environment

**Windows PowerShell:**

```powershell
venv\Scripts\Activate.ps1
```

**Windows Command Prompt:**

```cmd
venv\Scripts\activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Chatbot

```bash
python chatbot.py
```

---

## 💬 Example Conversation

```text
========================================
        🤖 Welcome to DecodeBot
========================================

Type 'help' to see available commands.
Type 'exit' to quit.

You: hello
Bot: Hi! Welcome to DecodeBot. How can I help you?

You: who are you
Bot: I am DecodeBot, a rule-based AI chatbot.

You: thanks
Bot: You're welcome!

You: something random
Bot: Sorry, I don't understand that yet.

You: exit
Bot: Goodbye! Have a great day.
```

---

## 🧠 Concepts Learned

This project helped strengthen my understanding of:

* Python fundamentals
* Control flow
* `if`, `elif`, and `else`
* `while` loops
* `break`
* Dictionaries
* Key-value mapping
* String manipulation
* Input sanitization
* Rule-based decision making
* Fallback mechanisms
* Basic AI architecture

---

## 🔮 Future Improvements

The chatbot can be extended beyond the basic internship requirements with:

* [ ] More intents and conversational patterns
* [ ] Multiple responses for the same intent
* [ ] Randomized responses
* [ ] User-name personalization
* [ ] Date and time commands
* [ ] Conversation history
* [ ] Logging
* [ ] Tkinter graphical interface
* [ ] Web-based interface
* [ ] Voice input/output
* [ ] Database-backed knowledge base
* [ ] Hybrid rule-based + LLM architecture

---

## 📚 Learning Outcome

The project demonstrates that an AI system does not always require a machine learning model. A deterministic rule-based system can perform useful decision-making when its rules and expected inputs are clearly defined.

This project serves as a foundation for progressing from **rule-based systems → machine learning → deep learning → generative AI**.

---

## 👩‍💻 Author

**Pritasha Kabi**

B.Tech Computer Science Engineering Student

---

## 📄 Internship Project

**Artificial Intelligence — Project 1**

**DecodeLabs Industrial Training Program | Batch 2026**

This project was developed as part of the internship training 