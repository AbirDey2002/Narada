# Narada 📜
> *Like the divine sage who carries knowledge between worlds, Narada bridges the gap between unstructured documents and structured digital intelligence.*

**Narada** is an intelligent document ingestion and routing pipeline designed to automate the lifecycle of business documents—from ingestion and classification to data extraction and downstream delivery.

---

## The Vision
In many organizations, critical information is trapped in "static" formats like PDFs, scans, and emails. **Narada** acts as a universal hub that:
1. **Understands** the nature of any document.
2. **Extracts** high-fidelity structured data.
3. **Delivers** that truth directly to the systems that need it (Slack, Salesforce, QuickBooks, etc.).

By combining modern OCR, Large Language Models (LLMs), and a flexible routing engine, Narada transforms messy paperwork into actionable data pipelines.

---

## Key Components

### 1. Document Type Detection
Narada uses an AI-first classification layer to automatically identify incoming documents. Whether it's a **Resume**, a **Medical Record**, or a **Bill of Lading**, Narada knows what it's looking at before the extraction even begins.

### 2. Dynamic Extraction Schemas
Each document category has its own tailor-made schema.
- **Invoices:** Extract vendors, line items, and tax amounts.
- **Resumes:** Extract skills, experience, and certifications.
- **Legal Contracts:** Extract parties, expiry dates, and liability clauses.

### 3. Intelligent Routing Engine
A configurable rules engine that dictates where data flows based on extraction results.
*Example:* `"If Document = Invoice AND Total > $1,000, send to #finance-approvals on Slack AND create a bill in QuickBooks."`

### 4. Integration Marketplace
Pre-built connectors to industry-standard APIs, including:
- **Finance:** Xero, QuickBooks, NetSuite.
- **HR:** Greenhouse, Lever, HubSpot.
- **Operations:** Shopify, ShipBob, Zendesk.
- **Productivity:** Google Calendar, Jira, Slack.

---

## Supported Document Types
Narada is designed to handle a diverse range of industries:

| Category | Document Types |
| :--- | :--- |
| **Financial** | Invoices, Receipts, Bank Statements, Financial Reports |
| **Legal & Compliance** | Contracts, Regulatory Filings, Court Pleadings |
| **HR & People** | Resumes/CVs, Employment Contracts, Academic Transcripts |
| **Healthcare** | Medical Records, Prescriptions, EOBs |
| **Logistics & Ops** | Bills of Lading, Customs Declarations, Purchase Orders |
| **Real Estate** | Property Deeds, Lease Agreements |
| **Knowledge** | Research Papers, News Articles |

---

## 🛠️ The Technology Stack
Narada leverages a tiered OCR strategy to balance cost and accuracy:
- **Local/Fast:** Tesseract & PaddleOCR for clean, printed text.
- **High-Fidelity Cloud:** AWS Textract, Google Document AI, or Azure Document Intelligence for complex layouts and handwriting.
- **Reasoning Layer:** Claude API / Gemini for semantic understanding and JSON structuring.

---

## GitHub Description
*An intelligent document ingestion pipeline that extracts, understands, and routes any document to any downstream API.*

---

## Culturally Inspired
The name **Narada** is drawn from Hindu mythology, representing the celestial sage and divine messenger who travels between the heavens and the earth, delivering vital information wherever it is needed. This project aims to bring that same spirit of seamless delivery to the world of data automation.
