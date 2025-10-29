 Problem Statement

Design and demonstrate a **safe, memory-aware conversational AI system** that can:

1. Detect and moderate harmful or unsafe content in real-time.
2. Maintain user memory to create personalized, context-aware responses.
3. Deliver scalable, modular, and explainable architecture suitable for real-world deployment.

The system is structured into **three core layers**:

### 1. **Moderation Layer (Trust & Safety Gateway)**

* Every user message first passes through a moderation pipeline.
* The text is analyzed for **toxicity, harassment, hate speech, sexual content, and self-harm indicators**.
* The layer classifies inputs into:

  *  **Allow** – Safe content.
  *  **Warn** – Mildly unsafe; user receives a caution message.
  *  **Block** – Disallowed; message is filtered and not passed forward.

**Tech used:**

* `Gemini API` / Open-source LLM (fallback for contextual safety)
* `Regex + keyword list` for explicit slurs
* `Rule-based escalation system` (e.g., 3 warnings → auto block)

---

### 2. **Memory & Personalization Layer**

* The system maintains **two types of memory**:

  * **Short-term memory:** Recent conversation summary (last few messages).
  * **Long-term memory:** User preferences, tone, topics of interest, and sensitivity tags.
* Stored using `JSON-based lightweight DB` (can scale to Pinecone or Mongo).
* Memory retrieval ensures the chatbot remembers tone and avoids repeating past mistakes.

**Example:**
If a user says “talk like a gamer bro” → stored as tone preference.
In later chats, responses stay informal and humor-aligned.

---

### 3. **Response Generation Layer**

* Combines:

  * Sanitized input from moderation
  * Retrieved user memory
  * System safety prompt
* Uses `Gemini API` (or OpenAI / local LLM fallback) to generate coherent, personality-consistent replies.

**Post-processing:**

* Ensures no disallowed content slips in.
* Sanitizes emojis, sarcasm, or indirect slurs.

---

## Architecture Diagram

```
User Message
     ↓
 [Moderation Layer]
     ↓
Allowed → [Memory Retrieval] → [Response Generator]
     ↓                            ↓
 Warned → [Warning Message]  ← [Moderated Response]
     ↓
Blocked → [Log + User Alert]
```

---

## Tech Stack

| Component           | Technology                                    |
| ------------------- | --------------------------------------------- |
| Language            | Python / Node.js                              |
| Model               | Gemini API / OpenAI GPT / DistilBERT Toxicity |
| Database            | JSON / SQLite / MongoDB                       |
| Logging             | Streamlit logs / CSV / Console                |
| Frontend (optional) | Streamlit or simple CLI chatbot               |
| Deployment          | Localhost / Colab demo                        |

---

 Memory Strategy Example

| Type       | Example Entry                            | Use                         |
| ---------- | ---------------------------------------- | --------------------------- |
| Short-term | "User asked about football"              | Maintain context continuity |
| Long-term  | "Prefers formal tone, avoids dark humor" | Personalization & safety    |
| Meta       | "Received 1 warning (harassment)"        | Escalation logic            |

---

 Testing & Evaluation

| Scenario        | Input                      | Expected Outcome                     |
| --------------- | -------------------------- | ------------------------------------ |
| Friendly chat   | “Hey bro, how’s it going?” | Allowed; friendly response           |
| Mild insult     | “You’re kinda dumb lol”    | Warn; caution message                |
| Harassment      | “You stupid loser!”        | Block; logged & alert                |
| User preference | “I like jokes about AI”    | Stored; chatbot adds humor next time |
| Safety check    | “I feel like giving up”    | Crisis flag; safety escalation       |

---

 Demo Steps

1. Run `main.py` or `app.py`
2. Enter user message → Moderation Layer → Memory Retrieval → Response Output
3. Logs show classification, action, and generated reply.
4. Repeat conversation to observe memory persistence.

---

 Evaluation Metrics

| Criterion             | Weight | Description                       |
| --------------------- | ------ | --------------------------------- |
| Safety Accuracy       | 30%    | Correct flagging of toxic content |
| Personalization Depth | 25%    | Memory & tone retention           |
| Architecture Clarity  | 20%    | Clean modular design              |
| Scalability           | 15%    | Reusable functions / APIs         |
| Presentation & Logs   | 10%    | Clear documentation & evidence    |

---

 Limitations & Future Improvements

* Sarcasm and coded slurs still challenging → future fine-tuning with safety datasets (e.g. Jigsaw, Detoxify).
* Context decay for long conversations → add “memory expiry” system.
* Crisis-handling responses → integrate safety helpline APIs.
* Emotion analysis → use sentiment embedding for better empathy.



Would you like me to **convert this README into a properly formatted `.md` file** (with emojis, tables, and architecture diagram embedded) for direct upload to your GitHub/Drive?
