# Dual-Model Pipelines

The Dual-Model Pipeline is a unique feature of Gemma CLI that chains **Gemma 3** and **Gemini Flash** together into a multi-round reasoning sequence. This maximizes both broad knowledge and local session context.

There are two distinct modes: **Big Brother** and **Little Sister**.

---

## 👨‍🏫 Big Brother (`/bigBrother`)
**Flow**: `Gemini Flash` → `Gemma 27B` → `Gemini Flash`

Use this for **complex technical questions** where you need deep general knowledge but also precise local accuracy.

1.  **Broad Knowledge**: Gemini Flash provides an initial high-level answer based on its massive training data.
2.  **Contextual Correction**: Gemma 27B reviews Gemini's answer using your **entire session history** (your OS, current project, local files). She flags anything Gemini got wrong or missed.
3.  **Final Synthesis**: Gemini Flash incorporates those corrections to produce a perfect, context-aware final answer.

---

## 👩‍👧 Little Sister (`/littleSister`)
**Flow**: `Gemma 27B` → `Gemini Flash` → `Gemma 27B`

Use this for **iterative refinement** or when your query is highly dependent on your local files.

1.  **Local Context First**: Gemma 27B provides an answer based strictly on your session and files.
2.  **Creative Expansion**: Gemini Flash reviews the answer and adds missing perspective, better approaches, or edge cases from its broader knowledge base.
3.  **Final Unification**: Gemma 27B synthesizes everything into a unified response that prioritizes your local session constraints.

---

## 🚀 How to Use

Simply prefix your query with the pipeline name:

```text
/bigBrother Explain how to implement OAuth in this specific project.
```

```text
/littleSister Refactor my current script to be more performant.
```

---

## 📊 Benefits of the Pipeline

*   **Quota Isolation**: Since Gemma and Gemini use independent API quota buckets, these pipelines help you avoid hitting rate limits on a single model.
*   **Intermediate Reasoning**: The CLI displays every intermediate step (the raw answer, the corrections, the synthesis) so you can see exactly how the AI arrived at the conclusion.
*   **Hybrid Intelligence**: It combines the high-fidelity multimodal reasoning of Gemini with the precise, agentic logic of the Gemma workstation.

---

**Next Steps**: See how [[Smart Trim & Context]] keeps these complex pipelines stable over long sessions.
