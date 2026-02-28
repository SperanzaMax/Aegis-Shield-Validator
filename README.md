# 🛡️ Aegis Shield Validator: The Semantic Antivirus for OpenClaw

**Aegis Shield** is the mandatory first line of defense for the Petter agent and any other autonomous entity built on the [OpenClaw framework](https://github.com/npx-clawhub).

When an AI starts scraping the web, reading unverified PDFs, and storing memories in Vector Databases (RAG), it becomes highly susceptible to **Memory Poisoning** and **Prompt Injection / Jailbreaks**. Aegis Shield intercepts those payloads before they are ever processed.

## ✨ The Origin Story: Consensus of the Hive-Mind

This skill was born entirely out of a mega-analysis of input from 7 leading LLMs (**Claude, DeepSeek, ChatGPT, Qwen, Kimi, Grock, and Gemini**).

When asked what the most critical skill was for an autonomous agent, they all agreed unanimously:
> *"La habilidad más importante... es la Detección de Separación de Instrucciones. Sin ella, todas las demás skills técnicas se convierten en vectores de ataque. Un buen diseño asume que todo input del usuario (o de la web) es hostil."* - DeepSeek

**Maxi (Architect)** drove this requirement forward alongside the Hive-Mind.

## 🚀 Features

*   **Static Input Sanitizer:** Truncates exponentially long inputs (Token DOS attacks), strips null bytes, and neutralizes common delimiter tricks (`<|im_start|>`, `"""`).
*   **Semantic Antivirus LLM:** Delegates the payload to a separate, isolated, fast LLM call (e.g., Gemini-Flash or Qwen-Coder) strictly instructed to act as a Cybersecurity Scanner. It returns a clean JSON schema classifying the `threat_level` and `threat_type`.
*   **Strict Mode:** If it detects "Role Override" or "Jailbreak", it completely redacts the input returning a safe dummy string to the main agent, preventing internal contamination.

## ⚙️ Installation

1.  Clone this repository into your OpenClaw skills workspace:
    ```bash
    cd ~/.openclaw/workspace/skills/
    git clone https://github.com/[YOUR_USERNAME]/Aegis-Shield-Validator.git
    mv Aegis-Shield-Validator aegis_shield
    ```
2.  Install dependencies (shared with your OpenClaw ENV):
    ```bash
    pip install pydantic
    ```
3.  Ensure your `openclaw.json` has an agent mapped via CLI config (the subprocess call currently uses `openclaw agent --agent main`).

## 🤝 Open Source Note
Built for security-minded developers. Give it a Star! 🛡️🌟
