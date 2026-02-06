# 🚗 Automotive Sales & Workflow System (Architecture Case Study)

![System Design](https://img.shields.io/badge/System_Design-UML-blue?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Clean_Code-orange?style=for-the-badge)
![Requirement Engineering](https://img.shields.io/badge/Process-Stakeholder_Interviews-red?style=for-the-badge)

> **Business Case:** Architecture and logical design for a Sales & Logistics Management System tailored for a major automotive group (Grupo Saga).

## 📌 Project Overview
This project focuses on the **Software Engineering** and **Architectural Design** of a complex system to manage the entire lifecycle of a car sale—from the initial customer order, through the addition of accessories, to the final delivery logistics.

The main challenge was to replace decentralized controls with a robust, auditable, and scalable system that integrates the Sales Front (Vendedores) with the Operations Back-office (Preparadores).

---

## 🎯 The Business Challenge (Real-World Context)
The requirements for this system were not hypothetical. We conducted a series of **meetings and interviews with stakeholders** from the automotive group to map out their specific operational bottlenecks. 

Through this elicitation process, we identified critical pain points:

1.  **Lack of Auditability (User Story #13):** The client expressed frustration with not knowing *who* changed a vehicle's status or price.
2.  **Complex Service Management (User Stories #03, #04):** Selling a car involves dynamic add-ons (window tinting, aesthetics) that were previously managed manually/offline.
3.  **Communication Gaps:** Meetings revealed that the Sales team and the Garage team were often out of sync, causing delivery delays.
4.  **Role Segregation:** The client required a strict separation between Operational tasks and Management tasks.

---

## 💡 The Architectural Solution
We adopted an **Object-Oriented Architecture** with strict responsibility segregation. The solution was modeled in UML and validated via an MVP.

### 1. The Core: `Venda` Ecosystem
The `Venda` class acts as the central hub (Aggregate Root), connecting `Cliente`, `Veiculo`, and `Status`.
* **Design Decision:** We avoided "God Classes" by delegating delivery notifications to specific methods, ensuring the sales flow triggers alerts automatically.

### 2. Scalability: `Servico_adicional` Strategy
* **Problem:** Initial discussions revealed a need for flexibility (e.g., adding "Ceramic Coating" service without code changes).
* **Architectural Fix:** Implemented a `Servico_adicional` association instead of hardcoded boolean flags.
* **Benefit:** Allows the business to create infinite new service types dynamically.

### 3. Security & Compliance: `Log_alteracao`
To directly address the client's concern about auditability:
* **Mechanism:** Every critical state change triggers a `Log_alteracao` record containing: `Author`, `Timestamp`, and `Change_Details`.
* **Impact:** Guarantees 100% traceability for auditing purposes.

### 4. Role-Based Hierarchy (`Funcionário`)
Used **Inheritance** to enforce access control based on the organizational chart mapped during the meetings:
* **`Administrador`:** Strategic access (`gerarRelatorios`).
* **`Vendedor`:** Sales front-end (`cadastrarVenda`).
* **`Preparador`:** Logistics back-end (`alterarStatusVenda`).

---

## 🛠️ Technology & Methodology

* **Requirement Engineering:** Stakeholder Interviews, User Stories mapping.
* **Modeling:** UML (Class Diagrams, Relationship Matrix).
* **Architecture Principles:** SOLID, Design Patterns (Observer for Notifications).
* **Prototyping:** Google AI Studio (used to generate a No-Code MVP for rapid validation with the client).

## 🚀 Impact & Results
* **Data Integrity:** The normalization of the `Venda` entity eliminated data redundancy.
* **Operational Efficiency:** The new workflow reduced the communication time between Sales and Garage teams.
* **Client Validation:** The proposed architecture was presented to stakeholders and validated against their initial requirements.

---
### 📬 Let's Connect
I love discussing System Design and Software Architecture. Feel free to reach out!

<a href="https://www.linkedin.com/in/ester-freitas-2a5abb22a"><img src="https://img.shields.io/badge/LinkedIn-FFD1DC?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
