# NovaTech AI Customer Support Agent

An AI-powered customer support assistant built using **n8n, Google Gemini, and Retrieval-Augmented Generation (RAG)** for a simulated e-commerce laptop store.

The assistant answers customer questions using a company knowledge base, captures customer enquiries, stores information in Google Sheets, and sends email notifications.

## Project Overview

Customer support teams often handle repetitive questions about product information, shipping, returns, refunds, and warranty policies.

This project demonstrates how an AI-powered support assistant can automate common customer interactions while retrieving answers from a predefined knowledge base.

NovaTech is a simulated e-commerce business created for this portfolio project.

## Key Features

- AI-powered customer support through a chat interface.
- RAG-based responses using NovaTech's store policy documents.
- Knowledge retrieval using vector embeddings and a vector store.
- Customer enquiry collection.
- Automatic customer data storage in Google Sheets.
- Gmail notifications for customer enquiries.
- Conversation memory for contextual interactions.
- Fallback behaviour for questions not covered by the knowledge base.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini | AI language model |
| Google Gemini Embeddings | Text embeddings |
| Simple Vector Store | Document storage and retrieval |
| RAG | Knowledge-grounded responses |
| Google Sheets | Customer enquiry storage |
| Gmail | Email notifications |

## Workflow Architecture
![NovaTech AI Architecture](NovaTech_Architecture.png)

### 1. AI Customer Support Workflow

- Customer submits a question through the chat interface.
- The AI Agent receives the question.
- The retrieval tool searches the NovaTech knowledge base.
- Relevant information is provided to the Gemini model.
- The AI Agent generates a response.
- Customer enquiry details are collected and stored in Google Sheets.

### 2. Knowledge Base and RAG Workflow

- Store policy document is uploaded.
- The document is loaded and split into smaller text chunks.
- Gemini Embeddings converts the chunks into vector representations.
- The vectors are stored in the Simple Vector Store.
- When a customer asks a question, relevant document content is retrieved for the AI Agent.

### 3. Gmail Notification Workflow

- Customer enquiry information is processed.
- A notification email is sent through Gmail.

## Knowledge Base

The NovaTech knowledge base contains simulated store policies covering:

- Product information
- Shipping and delivery
- Returns and refunds
- Warranty policies
- Payment methods
- Customer support information

The assistant uses retrieved knowledge instead of inventing policy details.

## Testing and Validation

The project was tested with different customer queries, including:

- Return policy enquiries.
- Manufacturing defect return questions.
- Extended warranty questions.
- Unsupported policy questions.
- Customer enquiry submission.

Customer information was successfully stored in Google Sheets, and Gmail notifications were received during testing.

## Project Structure

- `NovaTech_Support_Bot.json` – Main AI customer support workflow.
- `NovaTech_Gmail_Notification.json` – Email notification workflow.
- `NovaTech_Store_Policies.txt` – Knowledge base document.

## Project Limitations

- NovaTech is a simulated e-commerce business.
- The project does not connect to a real e-commerce order management system.
- It does not process actual payments, refunds, or product orders.
- AI responses depend on the available knowledge base and model behaviour.

## Learning Outcomes

Through this project, I gained practical experience with:

- Building AI agents using n8n.
- Implementing Retrieval-Augmented Generation.
- Working with vector embeddings and vector stores.
- Integrating Google Gemini with automation workflows.
- Connecting Google Sheets and Gmail.
- Testing AI responses and handling unsupported questions.

---

**Project Type:** AI Application / Automation Portfolio Project  
**Built With:** n8n, Google Gemini, RAG, Google Sheets, Gmail
