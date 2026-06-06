# 🏛️ System Architecture Portfolio

This repository serves as a showcase for high-level system design, architectural patterns, and engineering workflows. To comply with professional NDAs and security protocols, proprietary source code has been abstracted into architectural documentation and design patterns.

---

## 🚀 Featured Architecture: Supplier Identification & Deduplication Microservice

### 📌 Overview
This system was engineered for the **Risk Management Directorate of Sri Lanka Customs**. The objective was to modernize a legacy monolithic Java-based supplier identification system into a high-performance, maintainable microservice architecture.

### ⚙️ Architectural Workflow
The system utilizes an event-driven flow to process high-volume Customs Declarations (CusDec) data:

1. **Ingestion Layer:** FastAPI RESTful endpoints receive raw supplier records.
2. **Normalization Layer:** Cleans input strings, removing noise and standardizing formats.
3. **Matching Engine:** Utilizes advanced text similarity techniques:
   - **TF-IDF Vectorization** for feature extraction.
   - **Fuzzy String Matching** to account for typographical variations in supplier names.
4. **Persistence Layer:** SQLAlchemy ORM ensures thread-safe interaction with the central Risk Management Database.
5. **Validation Loop:** Implements functional equivalence testing against legacy outputs to ensure 100% data integrity during production handover.

### 🛠️ Key Design Patterns & Skills
* **Microservices Strategy:** Decoupling legacy monoliths for better maintainability and scalability.
* **Data Integrity:** Ensuring atomic transactions in database persistence.
* **Performance Optimization:** Leveraging vectorization for high-speed text matching.
* **Enterprise Standards:** Strict adherence to functional validation and secure deployment protocols.

---
*Note: Due to the sensitivity of government data and intellectual property, the source code for this project is confidential and restricted under NDA.*
