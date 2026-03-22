# 🛰️ Project Overview: VikaasLoop

**VikaasLoop** is not merely a script; it is an autonomous engine designed to traverse the critical gap between raw, unstructured data and a highly specialized Large Language Model. 

While traditional machine learning pipelines resemble a manual assembly line—requiring constant human intervention, subjective decision-making, and repetitive manual coding—VikaasLoop introduces a **self-sustaining evolution**. It utilizes a sophisticated **5-agent architecture** to autonomously generate synthetic data, train models, evaluate performance against rigorous benchmarks, and critically, *learn from its own mistakes* via a persistent **Skills Library**.

---

## 🏗️ The 5-Agent Architecture

The system is constructed on a modular, asynchronous loop. Each agent operates as an isolated micro-service with a distinct responsibility, ensuring that the complexity of the system is managed through clear separation of concerns.

### 1. 🧠 DataGen Agent (The Creator)
This agent acts as the synthetic curriculum designer. It consumes seed prompts and leverages high-intelligence models like **Gemini 2.0 Flash** to generate vast quantities of training data.
*   **Key Responsibilities:** Ensuring semantic diversity, strict format adherence, and cleaning "dirty" JSON outputs.
*   **Output:** High-quality, synthetic instruction-response pairs ready for fine-tuning.

### 2. 📦 ModelManager Agent (The Librarian)
The custodian of local weights. It abstracts away the complexity of hardware interactions.
*   **Key Responsibilities:** Managing model downloads from HuggingFace Hub, handling version control for adapters, and preparing base models for memory-efficient quantization.
*   **Philosophy:** It ensures the "brain" of the system is always ready for surgery.

### 3. ⚡ Training Agent (The Workhorse)
The computational engine of the loop. It executes aggressive **4-bit QLoRA fine-tuning** using the `PEFT` and `Accelerate` stack.
*   **Key Responsibilities:** Precision memory management, gradient tracking, and loss calculation.
*   **Technical Edge:** It dynamically adjusts to hardware constraints to prevent crashes while maximizing learning throughput.

### 4. ⚖️ Eval Agent (The Judge)
The quality assurance officer. It provides the objective feedback necessary for self-improvement.
*   **Key Responsibilities:** Pitting the fine-tuned model against the base model, comparing outputs against ground truth or seed intent, and assigning a quantitative **"Skill Score."**
*   **Outcome:** It identifies failure modes and certifies whether an iteration has produced a superior model.

### 5. 🎻 Orchestrator Agent (The Conductor)
The central nervous system. It coordinates the handoffs between the other four agents, maintaining the rhythm of the loop.
*   **Key Responsibilities:** Managing global state via SQLite, interpreting evaluation metrics, and deciding whether the loop requires another iteration or if the quality target has been met.

---

## 🚀 Getting Started

### Prerequisites
Before ignition, ensure your hardware and environment meet the rigorous demands of autonomous training.

| Requirement | Specification |
| :--- | :--- |
| **Hardware (GPU)** | **Minimum:** 12GB VRAM (e.g., RTX 3060) for 7B parameter models.<br>**Recommended:** 24GB VRAM (e.g., RTX 3090 / 4090) for production-grade runs. |
| **Environment** | Python 3.11+. Linux (Ubuntu) is preferred for native CUDA support. Windows users should utilize **WSL2** for stability. |
| **API Keys** | A valid **Google AI Studio API Key** is mandatory for the DataGen and Eval stages. |

### Installation

Clone the repository and prepare your environment:

```bash
git clone https://github.com/LucidAkshay/vikaasloop.git
cd vikaasloop

# Create a virtual environment
python -m venv venv

# Activate the environment
# On Linux/Mac:
source venv/bin/activate
# On Windows:
.\venv\Scripts\activate

# Install in editable mode with development tools
pip install -e ".[dev]"
```

---

## ⚙️ Configuration & Environment

The engine requires a strict configuration setup to ensure security and functionality. Create a `.env` file in the root directory before your first run.

```env
# .env Configuration

# Required for Synthetic Data Generation & LLM-as-a-Judge Evaluation
GEMINI_API_KEY="YOUR_GOOGLE_AI_STUDIO_KEY"

# Database Connection (Defaults to local SQLite)
DATABASE_URL="sqlite:///./vikaasloop.db"

# Security: Secret key for FastAPI Dashboard JWT signing
JWT_SECRET="YOUR_SUPER_SECRET_SECURE_STRING"

# Storage: Local directory for persisting LoRA adapters
MODEL_PATH="./models"
```

---

## ⚠️ The Senior Engineer / Founder Reality Check

Before you trigger a live training run—whether in Jalandhar or on a cloud instance—you must understand the **failure modes**. This is not a magic box; it is a high-performance engine that requires respect.

### 1. VRAM Bottlenecks
Even with 4-bit quantization, LoRA adapters consume significant memory during the **backward pass**. 
*   **The Risk:** If your batch size is too high, the `TrainingAgent` will trigger an **OOM (Out Of Memory)** error, crashing the loop.
*   **The Fix:** Always start with a `batch_size` of `1` or `2`. Use `gradient_accumulation_steps` to simulate larger batches without blowing up your VRAM.

### 2. Synthetic Data Hallucination
The `DataGen Agent` is only as smart as the seed prompts you provide.
*   **The Risk:** If your instructions are vague, the agent will generate low-quality "hallucinated" data. This creates a **"Garbage In, Garbage Out"** loop where the model confidently learns incorrect patterns.
*   **The Fix:** Invest time in crafting precise seed prompts.

### 3. Cost and Scalability
While the loop is autonomous, it is not free.
*   **The Risk:** Every iteration burns **Gemini API credits** for generation and evaluation.
*   **The Fix:** For large-scale runs, monitor your Google Cloud billing dashboard to avoid unexpected costs. Set daily quotas.

### 4. Database Concurrency
We use **SQLite in WAL (Write Ahead Logging) mode** to allow agents to report status while the dashboard reads data concurrently.
*   **The Limitation:** SQLite is file-based and not designed for multi-node clustering.
*   **The Fix:** If you plan to scale this across multiple servers, you must migrate the configuration to **PostgreSQL**.

---

## 🛡️ Security Logic

VikaasLoop implements a **Zero Trust** architecture for its internal API and external interfaces.

*   **🔐 JWT Scoping:** All dashboard actions and WebSocket streams require a valid, signed JWT token. No anonymous interactions are permitted.
*   **🧹 Path Sanitization:** Any user-provided `run_id` is aggressively sanitized. This prevents **Directory Traversal attacks**, ensuring that malicious actors cannot access your model storage or system files.
*   **🛡️ Kavach Integration:** The engine is architected to sit behind the **Kavach Tactical Firewall** for autonomous AI, ensuring that only verified, authenticated traffic reaches the Orchestrator.

---

## 🧪 Verification

Quality is not optional. Before every commit, the CI/CD pipeline executes the `verify_implementation.py` suite. This rigorous check ensures that:

1.  **JWT Logic** is consistent and secure.
2.  **Skills Library** vector math (cosine similarity) is accurate to the 4th decimal.
3.  **DataPartitioner** correctly splits training and evaluation sets without data leakage.

> **Rule:** Never push to `main` if the Verification Suite fails. A red test is a blocked deployment.