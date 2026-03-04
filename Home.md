# Welcome to the Gemma CLI Wiki

**Gemma CLI** is a high-performance, tool-aware terminal workstation designed for the Google Gemma 3 model family. It transforms your PowerShell console into a sophisticated agentic environment capable of system administration, autonomous research, and creative workflows.

---

## 🌟 Key Philosophy: Beyond the Chatbot

Unlike standard LLM interfaces, Gemma CLI is **Agentic**. 
*   **Autonomous Operation**: Gemma doesn't just suggest code; she writes it to your disk, tests it with Pester, and debugs the output.
*   **Tool-Aware Reasoning**: Using our dynamic `ToolLoader`, Gemma intelligently decides which tool to use (e.g., `searchdir` vs `browse_web`) based on your high-level goals.
*   **Tiered Intelligence**: The system dynamically scales the complexity of its instructions based on the model you use (27B vs 1B), ensuring peak performance on any hardware.

---

## 🚀 Quick Start in 3 Commands

If you have already followed the [[Installation & Setup]], here is how to start being productive:

1.  **Switch to your preferred power level**:
    ```text
    /model 3-27b
    ```
2.  **Verify your environment**:
    ```text
    "Look at my current directory and tell me what the most recent log file says."
    ```
3.  **Generate a visual concept**:
    ```text
    /tools  (to ensure 'imagen' is enabled)
    "Generate an image of a futuristic cyberpunk library."
    ```

---

## 🗺️ How to Use this Wiki

*   **For Users**: Check out [[Interactive Commands]] and the [[Model Selection Guide]] to master the interface.
*   **For Developers**: Dive into the [[Tool Development Guide]] to learn how to add your own `.ps1` tools to Gemma's brain.
*   **For Power Users**: Learn about [[Dual-Model Pipelines]] (`/bigBrother`) and [[Smart Trim & Context]] management.

---

> **Note**: Gemma CLI is optimized for Windows 10/11 and PowerShell 5.1+. It uses industry-standard DPAPI for security and a custom rendering engine for a beautiful terminal experience.
