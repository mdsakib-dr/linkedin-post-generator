# 🤖 AI-Powered LinkedIn Post Generator

> Generate professional, engaging LinkedIn posts in seconds — powered by LLaMA 3.3, LangChain, and an intelligent multi-agent routing system.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?style=flat-square&logo=python)
![LangChain](https://img.shields.io/badge/LangChain-LCEL-green?style=flat-square)
![Groq](https://img.shields.io/badge/Groq-LLaMA%203.3-orange?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-red?style=flat-square&logo=streamlit)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

---

## 📌 Project Overview

This project is an **AI Agent system** that generates high-quality LinkedIn posts based on a user-provided topic and preferred language. What makes it interesting is how it works under the hood: instead of using a single generic model, the system uses a **Router Agent** to intelligently classify the topic and dispatch it to the most appropriate **Specialized Writer Agent**.

Whether you're writing about the latest machine learning trends or sharing a leadership lesson, this system routes your request to the right expert — just like a real content team would.

Built with **LangChain's LCEL (Runnable pipelines)**, **Groq's ultra-fast LLaMA 3.3 inference**, and a clean **Streamlit** interface, this project demonstrates practical multi-agent design patterns in a real-world use case.

---

## ✨ Features

- **Topic-Based Input** — Accepts any topic and generates a tailored LinkedIn post around it
- **Language Support** — Generates posts in English, Bengali, or Spanish
- **Intelligent Routing** — A Router Agent classifies each topic as `Tech` or `General` before writing begins
- **Specialized Agents** — Two dedicated writer agents, each tuned for their domain:
  - 🖥️ **Tech Writer Agent** — Handles technology, AI, software, data science, and related topics
  - 💬 **General Writer Agent** — Handles leadership, career, motivation, business, and lifestyle topics
- **Post Quality Standards** — Every generated post follows LinkedIn best practices:
  - 2–4 concise, punchy paragraphs
  - Professional and engaging tone
  - Ends with a question or call-to-action to drive engagement
- **Automatic Enhancements** — Posts are enriched with relevant emojis and auto-generated hashtags
- **Fast Inference** — Powered by Groq's high-speed API for near-instant responses

---

## 🏗️ Architecture / Workflow

The system follows a clean, linear pipeline where each step feeds into the next. Here's how a user request travels through the system:

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER INPUT                               │
│                  (Topic + Language)                             │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                      ROUTER AGENT                               │
│         Reads the topic and classifies it as:                   │
│               "Tech"  ──or──  "General"                         │
└──────────────────────────┬──────────────────────────────────────┘
                           │
              ┌────────────┴────────────┐
              │                         │
              ▼                         ▼
┌─────────────────────┐     ┌───────────────────────┐
│   TECH WRITER AGENT │     │ GENERAL WRITER AGENT  │
│  (AI, code, data,   │     │ (leadership, career,  │
│   software topics)  │     │  lifestyle, business) │
└──────────┬──────────┘     └───────────┬───────────┘
           │                            │
           └────────────┬───────────────┘
                        │
                        ▼
         ┌──────────────────────────────┐
         │        RAW LINKEDIN POST     │
         │  (2–4 paragraphs, CTA/Q)     │
         └──────────────┬───────────────┘
                        │
                        ▼
         ┌──────────────────────────────┐
         │     ENHANCEMENT LAYER        │
         │  Adds Emojis + Hashtags      │
         └──────────────┬───────────────┘
                        │
                        ▼
         ┌──────────────────────────────┐
         │       FINAL OUTPUT           │
         │  Displayed in Streamlit UI   │
         └──────────────────────────────┘
```

### Step-by-Step Breakdown

1. **User Input** — The user enters a topic (e.g., "Retrieval-Augmented Generation") and selects a language from the Streamlit sidebar.
2. **Router Agent** — The topic is passed to the Router Agent, which uses a prompt and the LLaMA 3.3 model to determine whether the topic is `Tech` or `General`.
3. **Classification** — The Router returns a single-word label: either `"Tech"` or `"General"`.
4. **Conditional Routing** — Based on the classification, Python's conditional logic routes the input to the correct writer agent.
5. **Writer Agent** — The selected agent receives the topic and language, then generates a full LinkedIn post following strict formatting and tone guidelines.
6. **Enhancement** — The raw post is passed through an enhancement step that injects relevant emojis and appends a set of auto-generated hashtags.
7. **Final Output** — The polished post is rendered in the Streamlit UI, ready to copy and publish.

---

## 🧠 Agent Design Explanation

This project uses three distinct agents, each with a specific responsibility:

### 1. Router Agent
The Router Agent acts as the **traffic controller** of the system. Its only job is to read the user's topic and decide which writing specialist should handle it. It is intentionally kept simple — it doesn't write anything, it just classifies.

Its prompt instructs the model to respond with a single word: either `Tech` or `General`. This simplicity makes the output easy to parse and the routing logic reliable.

### 2. Tech Writer Agent
This agent is prompted to act as a **technology content specialist** for LinkedIn. It understands the nuances of writing for a technical-but-professional audience — people who care about AI, software engineering, data science, and innovation.

The prompt guides it to:
- Use clear, jargon-aware language (not overly academic)
- Highlight practical value and real-world impact
- Maintain a tone that's expert but approachable

### 3. General Writer Agent
This agent is prompted to act as a **professional lifestyle and career content writer**. It handles everything that falls outside the technology domain — motivation, leadership, personal growth, business strategy, and culture.

The prompt guides it to:
- Use an inspiring, human tone
- Focus on storytelling and relatability
- Drive engagement with reflective questions or bold statements

---

## 🔀 Routing Logic Explained

This is the heart of the system, and it's simpler than it sounds.

### How the Router Works

The Router Agent is built using a **LangChain LCEL Runnable pipeline**:

```
prompt_template | llm | output_parser
```

1. A `ChatPromptTemplate` is created with instructions telling the model: *"You are a topic classifier. Given a topic, respond with only one word — either 'Tech' or 'General'."*
2. The topic entered by the user is injected into this prompt.
3. The prompt is sent to the **Groq LLaMA 3.3** model.
4. A `StrOutputParser` strips any extra whitespace and returns the clean classification string.

### The Decision

Once the classification is returned, a simple Python conditional handles the routing:

```python
classification = router_chain.invoke({"topic": topic}).strip()

if classification == "Tech":
    response = tech_writer_chain.invoke({"topic": topic, "language": language})
else:
    response = general_writer_chain.invoke({"topic": topic, "language": language})
```

That's it. No complex logic, no fuzzy matching — the LLM does the heavy lifting of understanding what kind of topic it is, and Python handles the branching. This keeps the code clean, readable, and easy to extend.

### Why This Approach?

Using a prompt-based classifier instead of keyword matching means the router can handle ambiguous or creative topic descriptions gracefully. For example, "The rise of remote work culture in tech companies" would correctly be routed to the General agent (it's about culture, not technology), even though the word "tech" appears in the input.

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Language | Python 3.10+ | Core application logic |
| LLM Framework | LangChain (LCEL) | Building Runnable agent pipelines |
| LLM Model | LLaMA 3.3 via Groq API | Fast, high-quality text generation |
| UI | Streamlit | Interactive web interface |
| Environment | python-dotenv | Secure API key management |

---

## ⚙️ Installation Steps

Follow these steps to get the project running locally.

### 1. Clone the Repository

```bash
git clone https://github.com/mdsakib-dr/linkedin-post-generator.git
cd linkedin-post-generator
```

### 2. Create a Virtual Environment

```bash
# Create the virtual environment
python -m venv venv

# Activate it — macOS/Linux
source venv/bin/activate

# Activate it — Windows
venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Set Up Your Environment Variables

Create a `.env` file in the root of the project and add your Groq API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

> You can get a free Groq API key at [console.groq.com](https://console.groq.com).

---

## ▶️ Usage Instructions

Once installed and configured, launch the Streamlit app with:

```bash
streamlit run app.py
```

Your browser will automatically open to `http://localhost:8501`.

### In the App:

1. Enter your **topic** in the text input field (e.g., *"The impact of AI on software development"*)
2. Select your preferred **language** from the dropdown (English, Bengali, or Spanish)
3. Click **"Generate Post"**
4. Your LinkedIn post will appear on the right panel — complete with emojis and hashtags, ready to copy

---

## 📋 Example Inputs & Outputs

### Example 1 — Tech Topic

**Input:**
- Topic: `Vector databases and their role in AI applications`
- Language: `English`

**Classification:** `Tech`
**Agent Used:** Tech Writer Agent

**Output:**
```
🚀 Vector databases are quietly becoming the backbone of modern AI systems.

Unlike traditional relational databases, vector databases store data as high-dimensional 
embeddings — making it possible to search by meaning, not just keywords. This is what 
powers semantic search, recommendation engines, and retrieval-augmented generation (RAG) 
systems at scale.

Tools like Pinecone, Weaviate, and ChromaDB are making this technology more accessible 
than ever. Whether you're building a chatbot that remembers context or a search engine 
that understands intent, vector databases are worth exploring. 💡

What's your experience with vector databases in production? Drop your thoughts below! 👇

#AI #MachineLearning #VectorDatabase #RAG #SoftwareEngineering #LLM #TechInnovation
```

---

### Example 2 — General Topic

**Input:**
- Topic: `The importance of asking for feedback early in your career`
- Language: `English`

**Classification:** `General`
**Agent Used:** General Writer Agent

**Output:**
```
💬 Early in my career, I thought asking for feedback meant admitting weakness. 
I was wrong.

Feedback isn't criticism — it's a shortcut. It helps you see your blind spots, 
correct course faster, and build trust with the people around you. The professionals 
who grow the quickest aren't always the most talented — they're the ones who actively 
seek input and act on it. 🌱

The best time to ask for feedback isn't during your annual review. It's after every 
project, every presentation, every important conversation. Make it a habit, not an event.

What's the most valuable piece of feedback you've ever received? Share it below — 
it might help someone else. 👇

#CareerGrowth #ProfessionalDevelopment #Feedback #Leadership #Mindset #WorkplaceWisdom
```

---

## 📁 Project Structure

```
linkedin-post-generator/
│
├── app.py                  # Streamlit UI — main entry point
├── agents.py
│   ├──
│   ├   # Router Agent — classifies topic as Tech or General
│   ├   # Tech Writer Agent — generates posts for tech topics
│   └   # General Writer Agent — generates posts for general topics
│
├── utils.py
│         # Adds emojis and hashtags to the generated post
│
├── .env                    # Environment variables (not committed to Git)
├── requirements.txt
└── README.md
```

---

## 🔮 Future Improvements

There's a lot of room to grow this project. Here are some ideas worth exploring:

- **More Topic Categories** — Extend the router to classify topics into more granular categories (e.g., Finance, Health, Education) with dedicated writer agents for each
- **Tone Selector** — Let users choose the tone of their post: Inspirational, Educational, Storytelling, or Controversial
- **Post Length Control** — Add a slider to control post length (short punchy post vs. long-form thought leadership)
- **Memory & History** — Save previously generated posts and allow users to regenerate or tweak them
- **Direct LinkedIn Publishing** — Integrate with the LinkedIn API to post directly from the app
- **Feedback Loop** — Allow users to rate generated posts and use that signal to refine prompts over time
- **Multi-Model Support** — Let users switch between different LLM providers (OpenAI, Anthropic, Cohere) for comparison

---

## 🤝 Contributing

Contributions are welcome! If you have ideas for new features, improvements, or bug fixes, feel free to open an issue or submit a pull request.

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/your-feature-name`
3. Commit your changes: `git commit -m 'Add some feature'`
4. Push to the branch: `git push origin feature/your-feature-name`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## 🙋‍♂️ Author

Built with ❤️ by **[Md Sakib](https://github.com/mdsakib-dr)**

If you found this project helpful or interesting, consider giving it a ⭐ on GitHub — it helps others discover it too!

---

*This project was built as part of a portfolio to demonstrate practical multi-agent AI system design using LangChain and Groq.*
