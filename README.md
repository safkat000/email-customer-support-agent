# ✉️ Email-based Customer Support Agent (n8n, Llama 3.3 & Gmail)

An automated customer support agent workflow built in [n8n](https://n8n.io/) using the LangChain integration. The agent acts as an automated refund processing system, reading incoming emails via Gmail, evaluating eligibility against a refund policy using **Llama 3.3 70B** on **Groq**, and replying automatically to customers with precise draft emails.

This repository serves as a ready-to-import template to automate email-based support workflows.

---

## 📸 Workflow Showcase

### The n8n Agentic Pipeline
The pipeline polls Gmail for new messages, routes the content to a LangChain agent equipped with custom logic/tools, and issues an automated reply via Gmail:

![n8n Customer Support Workflow](./Workflow.png)

---

## 🛠️ How It Works

1. **Gmail Trigger (Ingestion):** Automatically polls your Gmail inbox (every minute) for new customer queries.
2. **AI Agent (Decision Maker):** A LangChain agent acting as *"Aria, customer support agent for Ecstasy (fashion e-commerce)"*. The agent:
   * Extracts customer info (e.g., order number, email).
   * Validates if a return/refund is requested within the **72-hour delivery window**.
   * Integrates mock tools (`lookup_order`, `calculate_time_elapsed`, `process_refund`, and `escalate_to_human`).
   * Ensures items are unworn, tagged, and not clearance items before processing.
3. **Groq Chat Model (Inference):** Uses **`llama-3.3-70b-versatile`** via Groq's low-latency API to handle policy reasoning and email generation.
4. **Reply to Message (Action):** Automatically sends a formatted email reply back to the customer's thread in Gmail.

---

## 🚀 Setup & Installation

Follow these steps to deploy this agent workflow in your own n8n instance:

### Prerequisites
* A running **n8n** instance.
* A **Groq API Key** (obtainable from the [Groq Console](https://console.groq.com/)).
* A **Gmail API credential** (Google Cloud Project with OAuth2 credentials configured in n8n).

### Step-by-Step Guide
1. **Clone this repository:**
   ```bash
   git clone https://github.com/safkat000/email-customer-support-agent.git
   cd email-customer-support-agent
   ```

2. **Import to n8n:**
   * Open your n8n workspace.
   * Create a new blank workflow.
   * Click the **three dots** in the top-right corner and select **Import from File**.
   * Select the `Email based Customer Support Agent.json` file.

3. **Configure Node Credentials:**
   * **Gmail Trigger & Gmail Reply Nodes:** Bind your Google OAuth2 credentials to both nodes.
   * **Groq Chat Model Node:** Double-click the node, click the credential dropdown, and add/verify your Groq API key.

4. **Activate the Workflow:**
   * Toggle the workflow to **Active** in the top-right corner of n8n to begin automatically polling Gmail for messages.
