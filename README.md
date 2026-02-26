SAP AI Hub: Multi-Lingual Technical Document Auditor (HVDC)
📌 Project Overview
In large-scale offshore HVDC projects (e.g., TenneT 2GW Portfolio), technical specifications (Lastenhefte) are often provided in German, while engineering standards and asset registers are managed in English. This project provides a Zero-Trust AI Orchestration on the SAP AI Hub to automate the auditing of these documents, ensuring data privacy and technical compliance.

🛠 Features & Capabilities
Security-First Architecture (GDPR): Automated PII masking using the SAP AI Core Anonymization Module. Sensitive names (e.g., "Stefan Müller") and emails are redacted at the infrastructure layer before reaching the LLM.

Bi-Directional Translation: Uses integrated SAP translation modules to ingest German specifications, perform high-precision technical reasoning in English, and output professional summaries in German for local stakeholders.

Technical Compliance Audit: Automatically compares customer requirements (Cooling capacity, Noise levels) against GE Global Standards, flagging "Fail" states for non-compliant parameters (e.g., 45 dB(A) vs 50 dB(A) standard).

Deterministic RDS-PP Mapping: Maps German technical terminology to international RDS-PP (ISO 81346) codes using a custom grounding layer.

🏗 Process Workflow
Ingestion: Ingest messy German technical specifications (PDF/Text).

Anonymization: Mask PII and sensitive data.

Grounding: Inject GE Global Engineering Standards into the context.

Logic Execution: Chain-of-Thought reasoning to identify risks.

Output Generation: Structured JSON for database integration.

📝 Evidence of Performance (The Trace)
The system demonstrates successful orchestration across multiple enterprise modules:

Input Masking (Privacy)
The system successfully identifies and redacts personnel information:

Raw: Erstellt von: Dipl.-Ing. Stefan Müller

Masked: Erstellt von: Dipl.-Ing. MASKED_PERSON

Mapping Audit (Classification)
The agent performs a 3-way alignment between German, English, and RDS-PP:

JSON
{
  "German_Term": "Thyristor-Ventile",
  "English_Translation": "Thyristor Valves",
  "RDS_PP_Designation": "=AB / -V1 / +VH"
}
📉 Impact for GE Vernova
Risk Mitigation: Early detection of "Over-spec" requirements (like strict noise limits) that could impact project budget/schedule.

Data Integrity: Automated population of the Asset Register from unstructured customer docs.

Communication Speed: Accelerates the review cycle between German TSOs and GE Global Supply Units.
