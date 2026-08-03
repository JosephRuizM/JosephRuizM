
# Hi there! I'm Joseph Ruiz Marenco 👋

### Systems / AI / Cybersecurity Engineer

**San José, Costa Rica** | `jogy.ruiz@gmail.com` | [LinkedIn](https://www.linkedin.com/in/joseph-ruiz-marenco/)

---

## 🚀 Professional Overview

I am an **Information Systems Engineering** student at the **National University of Costa Rica (UNA)**, specializing in the intersection of **Cybersecurity (AI security & system security)**, **Cloud Infrastructure (DevOps)**, and **AI Engineering**.

My core focus lies in designing robust software architectures, managing cloud infrastructure, creating useful AI solutions, and deploying production-ready Machine Learning pipelines. I bridge the gap between high-performance traditional computer systems and data-driven generative AI applications. Additionally, I secure software applications, perform vulnerability assessments and penetration testing on servers (Red Teaming), and explore the security boundaries of AI models.

**Long-term Goal:** To become a **Quantum Engineer**, specializing in quantum security (such as post-quantum cryptography) or  developing quantum Machine Learning (QML) algorithms.

---

## 🛠️ Technical Stack & Ecosystem

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ AI & DATA ► LangChain | RAG | pgvector | Vertex AI | Gemini 2.0         │
├─────────────────────────────────────────────────────────────────────────┤
│ BACKEND ► Python | FastAPI | C++ | MySQL | PostgreSQL                   │
├─────────────────────────────────────────────────────────────────────────┤
│ DEVOP & CLOUD ► Docker | Docker Compose | Nginx | AWS | GCP | Linux     │
└─────────────────────────────────────────────────────────────────────────┘
```

| Domain | Technologies |
| :--- | :--- |
| **Generative AI & Data** | LangChain, RAG Architectures, Vector Storage (`pgvector`), Vertex AI Studio, BigQuery ML, LLM Orchestration, Prompt Engineering |
| **Backend & Core** | Python (Pandas, NumPy), FastAPI, OOP, C++, Relational Databases (MySQL, PostgreSQL, HeidiSQL) |
| **Cloud & DevOps** | Docker, Docker Compose, Nginx, AWS, Google Cloud Platform (GCP), Azure AI, Networking (VPC), Git, CI/CD |

---

## 📂 Featured Production-Ready Projects

### 🧠 Generative AI, Intelligent Systems & AI Security

#### 🛡️ FacturaPro CR — Semantic POS & RAG Security Engine
* **Defense in Depth**: Co-developed a hybrid security architecture (Native C++ Edge Layer + Pinecone Cloud Semantic Layer) acting as a hardened firewall for corporate LLMs against OWASP Top 10 for LLMs.
* **Perimeter Performance**: Built a heuristic computational shortcut in C++ reducing interception latency to **~2.37 ms**, neutralizing direct prompt injections, homoglyph camouflage, and token-based Denial of Service (DoS) attacks at the local server level (**0 cloud tokens wasted**).
* **Semantic & Mathematical Isolation**: Orchestrated Pinecone geometric distance filters (`.score < 0.65`) via Python and optimized RAM/CPU overhead by 50% by sharing numpy embedding arrays between C++ and cloud layers.
* **Repository**: [RAG_rules_of_company](https://github.com)

#### 🧪 Prompt Injection Protection & AI Firewall
* **AI Red Teaming**: Developed a standalone AI firewall engine leveraging **FastAPI**, **ChromaDB**, and native C++ heuristics compiled via **pybind11** to parse and shred obfuscated semantic text injection variants.
* **Stress Tested**: Verified application resilience under strict concurrency benchmarks, successfully executing defense pipelines across **10,000 concurrent requests** with a 0% false-positive rate on legitimate business operations.
* **Repository**: [investigations_security_ia](https://github.com)

#### 🛰️ Semantic POS & RAG Analytics Engine
* **Architecture & Database**: Designed a next-generation semantic search engine and Retrieval-Augmented Generation (RAG) platform using **PostgreSQL (`pgvector`)** to achieve hybrid relational-vector storage for seamless text-embedding lookups.
* **API & Orchestration**: Developed asynchronous REST endpoints via **FastAPI** coupled with **LangChain** pipelines for robust system prompt orchestration.
* **Repository**: [Semantic-POS-RAG-Analytics](https://github.com/JosephRuizM/Semantic-POS-RAG-Analytics-)

#### 🩺 Medical LLM & Clinical Management Application (`app_medical_llm`)
* **Clinical Reasoning**: Engineered a modular healthcare system integrating Google's **Gemini 2.0 API** via **LangChain** for context-aware diagnostic automation and medical reporting.
* **Data Integrity**: Built a multi-table **MySQL** ledger wrapped in a native Python GUI, enforcing strict programmatic database transactional boundaries (**commits and automatic rollbacks**) to eliminate cross-contamination of digital medical records.
* **Repository**: [app_medical_llm](https://github.com/JosephRuizM/app_medical_llm)

#### 🤖 Multimodal AI Agents Deployment (GCP Vertex AI)
* **Cloud Pipelines**: Architected native data channels on **Google Cloud Platform (GCP)** to process parallel workflows across multi-channel inputs (Text, Image, Video, Voice) utilizing **Vertex AI Studio**.
* **Security & Data**: Enforced a strict **Least-Privilege Security Model** using delegated Service Accounts and custom GCP IAM roles, embedding predictive analytics via **BigQuery ML (BQML)** directly into the storage layer.
* **Repository**: [GCP-VertexAI-Multimodal-Agents](https://github.com/JosephRuizM/GCP-VertexAI-Multimodal-Agents)

---

### 🌐 Systems Engineering & DevOps Infrastructure

#### 🛒 Cloud-Native E-commerce & Automated Logistics Architecture
* **Cloud Infrastructure**: Architected a commercial web ecosystem deployed on **AWS/GCP**, binding **SSL/TLS certificates** at the gateway level to guarantee forced HTTPS routing and optimal SEO pathway indexing.
* **Transaction Resilience**: Integrated online payment gateways using asynchronous **REST APIs and Webhooks**, preventing data loss during transmission breaks.
* **Logistics Engine**: Programmed a dynamic backend cost matrix to automate localized shipping calculations across Costa Rica's administrative divisions.
* **Repository**: [Cloud-Native-E-commerce-Automated-Logistics-Architecture](https://github.com/JosephRuizM/Cloud-Native-E-commerce-Automated-Logistics-Architecture)

#### 🕶️ Spatial Computing & 3D CAD Orchestrator (R&D)
* **Computer Vision**: Built a markerless 3D architectural modeling tool in Python, leveraging **Google MediaPipe** for real-time webcam hand-gesture recognition and Euclidean telemetry calculations.
* **Graphics Optimization**: Constructed an immersive viewport inside the **Ursina Engine (Panda3D)**, applying asset instancing to bypass local CPU/GPU resource bottlenecks.
* **CAD Interoperability**: Developed an export pipeline to validate geometric manifold structures and serialize metadata into industry-standard **.dxf and .json** files.
* **Repository**: [Spatial-Computing-3D-CAD-Orchestrator-R-D-](https://github.com/JosephRuizM/Spatial-Computing-3D-CAD-Orchestrator-R-D-)

#### 🐳 Containerized Microservices Infrastructure & Monitoring
* **Orchestration & Proxy**: Containerized backend engines, web layers, and operational state servers into isolated environments using **Docker & Docker Compose**, deploying **Nginx** as a reverse proxy and load balancer.
* **Observability (SRE)**: Created an enterprise-grade telemetry dashboard combining **Prometheus & Grafana** to scrape resource performance metrics (CPU, Memory limits, Network I/O) tied to instant system alert thresholds.

---

## 💼 Professional Experience

#### 💻 Technical Support & Data Management Intern — Sistemas Simple *(Apr 2023 – Dec 2023)*
* **Database Operations**: Executed advanced SQL queries, schema migrations, and relational data auditing workflows for an enterprise ERP platform.
* **L2 Technical Support**: Diagnosed infrastructure bottlenecks, troubleshot production server incidents, and assisted in live client deployments.

#### 📈 Founder & Operations Manager — Postres NAO *(Nov 2019 – Present)*
* **B2B Negotiations**: Established commercial accounts and distribution channels with retail partners and coffee shop networks.
* **Cost Engineering**: Maintained rigorous supply-chain and cost-optimization metrics, securing historical business profit margins between 50% and 80%.

---

## 🗣️ Languages

* **Spanish** — Native (`Español Nativo`)
* **English** — Professional Working Proficiency (`C1`)
* **French** — Intermediate / Independent User (`B1`)
* **Italian** — Elementary / Beginner (`A1`)

---

## 🎯 Certifications & Education

* **B.S. Information Systems Engineering** | National University of Costa Rica (UNA) *(Feb 2025 – Nov 2028)*
* **Google Cloud Professional ML Engineer Path** *(In Progress)*
* **AWS Certified Cloud Practitioner**
* **Microsoft Azure AI Fundamentals (AI-900)**
* **CompTIA Security+ (SY0-701)** *(In Progress)*
* **Harvard CS50** – Introduction to Programming with Python
* **Harvard CS50** – Introduction to Artificial Intelligence with Python
* **freeCodeCamp** – Machine Learning with Python
* **DeepLearning.AI** – LangChain for LLM Application Development
* **DeepLearning.AI** – Retrieval Augmented Generation for Production with LangChain & LlamaIndex
* **AWS Certified Machine Learning Engineer - Associate (In Progress)**
* **DeepLearning.AI** – Red Teaming LLM Applications
* **DeepLearning.AI** – Safe and Reliable AI via Guardrails

---

## 📇 Connect With Me

* **Email**: [jogy.ruiz@gmail.com](mailto:jogy.ruiz@gmail.com)
* **LinkedIn**: [joseph-ruiz-marenco](https://www.linkedin.com/in/joseph-ruiz-marenco/)
* **WhatsApp / Phone**: [+506 8940-5386](https://wa.me)

