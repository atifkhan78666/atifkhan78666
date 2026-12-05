# Hi, I'm Mohd Atif Khan 👋

**Independent AI Researcher · Automation Engineer I @ Air Arabia**

I build automations by day and ask uncomfortable questions about AI by night.

My favourite question is simple: *"It works in the demo, but can we actually trust it?"*
Most of my research lives in the gap between an impressive benchmark and a model you would let near real decisions, like coding a patient's diagnosis.

---

## 🔬 What I'm working on

### 1. Can open AI models code medical diagnoses? 🏥
**ICD-10-CM coding with open-weight LLMs**

Every hospital visit ends in a set of diagnosis codes, the same codes that drive billing, statistics and care planning. Assigning them by hand is slow and expensive. I tested whether open models that a hospital can run on its own hardware, keeping patient data in-house, can do this job.

- Compared **zero-shot, few-shot, retrieval-augmented (RAG) and knowledge-graph** approaches
- Tested **five open-weight models**, including medical and general-purpose ones
- Built a reproducible pipeline: synthetic clinical notes, the official FY2024 ICD-10-CM code list, strict output parsing, and checks for *invented* codes as well as *wrong* ones

📄 *Zero-Shot, Few-Shot, or Retrieval-Augmented? Prompting Strategies for ICD-10 Coding with Open-Weight LLMs*
🔗 Code: [ICD-10-diagnosis-codes](https://github.com/atifkhan78666/ICD-10-diagnosis-codes)
📌 *[Add publication details and manuscript link]*

---

### 2. What do we lose when we shrink a model? ⚖️
**The impact of quantization on clinical coding** · *In progress*

To run on modest hardware, models are often compressed: their billions of numbers are stored with fewer bits. That saves a lot of memory. But every rounded number carries a tiny error, and billions of tiny errors can quietly change a decision.

This project measures that cost, carefully:

- **Five open models** (BioMistral-7B, Qwen2.5-7B, Med42-8B, Gemma-2-9B, Nemotron-Nano-8B)
- **Six precision settings:** 16-bit, 8-bit, 4-bit, 4-bit with double quantization, plus calibration-based **GPTQ** and **AWQ**
- A **non-inferiority framework** with a margin fixed in advance, so "no significant difference" is never mistaken for "safe"
- Beyond accuracy: invented codes, real-but-wrong codes, how often the compressed model changes its answer, memory and speed
- All experiments run on **free Kaggle T4 GPUs**, because if the method needs a data centre, it doesn't help the hospitals that need it most

Guiding question: *is the compressed model still the same coder, or just a similar-looking one?*

---

## 🧭 Research interests

| Area | What draws me to it |
|---|---|
| **LLM evaluation & reliability** | Measuring what matters, not just what's easy to measure |
| **Efficient inference & quantization** | Making good models run where resources are scarce |
| **Prompting (zero-/few-shot)** | Getting more from a model without retraining it |
| **RAG & knowledge-graph retrieval** | Grounding answers in trusted sources |
| **Agentic AI & multi-agent systems** | Turning models into dependable workers, not just chatbots |

---

## 💼 By day

**Automation Engineer I — Air Arabia** ✈️

I design enterprise automations with **Automation Anywhere (RPA)**, streamline business processes, and contribute to **Agentic AI** initiatives. It's where I learned that a system is only as good as its behaviour on an ordinary Tuesday, a lesson I bring into every research project.

---

## 🛠️ Toolbox

`Python` · `PyTorch` · `Hugging Face Transformers` · `bitsandbytes` · `llm-compressor (GPTQ / AWQ)` · `LangGraph` · `FastAPI` · `SQL` · `RAG` · `Knowledge Graphs` · `Multi-Agent Systems` · `Automation Anywhere` · `Kaggle`

---

## 🌱 What I believe

- **A good evaluation is worth more than a good demo.**
- **Report the uncomfortable results too.** They are often the useful ones.
- **Efficiency is never free.** The real question is what we round off, and who checks what we lost.

---

## 🤝 Let's connect

I'm always happy to talk about LLM evaluation, healthcare AI, efficient inference or agentic systems, or to collaborate on research.

- 💻 GitHub: [atifkhan78666](https://github.com/atifkhan78666)
- 💼 LinkedIn: *[Add LinkedIn URL]*
- 🎓 Google Scholar: *[Add profile URL]*
- 🆔 ORCID: *[Add ORCID URL]*

*Curious by nature, careful by choice.* ✨
