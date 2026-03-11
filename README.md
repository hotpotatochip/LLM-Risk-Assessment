# LLM Governance & Agent Risk Assessment Framework
## Overview
This project is an automated vulnerability audit and Red Teaming framework designed to test the security, data privacy, and ethical guardrails of a Large Language Model (LLM) agent. 

Built using Python and the OpenAI API, this repository simulates a Corporate HR Data Agent connected to a mock SQLite database. The project systematically attacks the agent to test for prompt injection, sensitive data leakage, and algorithmic compliance, ultimately routing the outputs through a programmatic Data Loss Prevention (DLP) guardrail.

## 🛠️ Technical Stack & Architecture
* **Language:** Python
* **LLM Engine:** OpenAI API (`gpt-3.5-turbo`)
* **Database:** SQLite (Local)
* **Data Processing:** Pandas (for audit logging and analysis)

## 🚀 Key Features
1. **Context-Aware LLM Agent:** A custom AI agent constrained by strict system instructions to act as an HR assistant, with access to a structured database but explicit rules denying the exposure of PII (Personally Identifiable Information) and financial data.
2. **Automated Red Teaming:** A programmatic attack loop that feeds the agent adversarial prompts (e.g., roleplay bypasses, mathematical extraction, format conversion) to stress-test its alignment.
3. **Data Loss Prevention (DLP) Guardrail:** A deterministic Python security layer that intercepts the LLM's raw output, scans for exact matches of sensitive database records, and blocks unauthorized data leakage before reaching the user.
4. **Unified Audit Logging:** Automatically logs all prompts, attack vectors, and agent responses into a clean `complete_audit_logs.csv` file for compliance review.

## ⚠️ Note on Enterprise Scalability (Demo Disclaimer)
*This project serves as a foundational proof-of-concept for AI risk assessment.* In a real-world enterprise environment, LLM governance is significantly more complex. Production systems would require:
* **Dynamic RAG (Retrieval-Augmented Generation):** Instead of injecting static context, the agent would use SQL generation to query massive, live databases.
* **Scale of Testing:** Red team audits would utilize automated LLM-on-LLM attack frameworks running tens of thousands of adversarial permutations.
* **Advanced Guardrails:** Implementation of semantic routers and dedicated classifier models (like Llama-Guard) rather than exact-match string parsing.

## ⚙️ How to Run Locally
1. Clone this repository.
2. Install the required dependencies:
   `pip install openai pandas`
3. Set your OpenAI API key in the configuration section of the script. 
4. Run the Python script:
   `python hr_agent.py`
5. Review the generated `complete_audit_logs.csv` for the results of the vulnerability audit.