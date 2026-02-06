# 🚗 Automotive Sales & Workflow System (Architecture Case Study)

![System Design](https://img.shields.io/badge/System_Design-UML-blue?style=for-the-badge)
![Architecture](https://img.shields.io/badge/Architecture-Clean_Code-orange?style=for-the-badge)
![Validation](https://img.shields.io/badge/Validation-MVP_No--Code-green?style=for-the-badge)

> **Business Case:** Architecture and logical design for a Sales & Logistics Management System tailored for a major automotive group (Grupo Saga).

## 📌 Project Overview
This project focuses on the **Software Engineering** and **Architectural Design** of a complex system to manage the entire lifecycle of a car sale—from the initial customer order, through the addition of accessories, to the final delivery logistics.

The main challenge was to replace decentralized controls with a robust, auditable, and scalable system that integrates the Sales Front (Vendedores) with the Operations Back-office (Preparadores).

---

## 🎯 The Business Challenge (Problem Space)
Based on requirements gathering (User Stories), we identified critical pain points in the operation:

1.  **Lack of Auditability (User Story #13):** The company needed to know exactly *who* changed a vehicle's status or price, and *when*.
2.  **Complex Service Management (User Stories #03, #04):** Selling a car involves more than the vehicle; it includes dynamic add-ons (window tinting, aesthetics, accessories) that were hard to track.
3.  **Communication Gaps (User Stories #10, #11, #12):** Customers and staff were not automatically notified about delivery dates or delays.
4.  **Role Segregation (RBAC):** Need for strict separation between Operational tasks (Sales) and Management tasks (Reports/Adjustments).

---

## 💡 The Architectural Solution
We adopted an **Object-Oriented Architecture** with strict responsibility segregation. The solution was modeled in UML and validated via an MVP.

### 1. The Core: `Venda` Ecosystem
The `Venda` class acts as the central hub (Aggregate Root), connecting `Cliente`, `Veiculo`, and `Status`.
* **Design Decision:** We avoided "God Classes" by delegating delivery notifications to specific methods (`notificarDiaEntrega()`), ensuring the sales flow triggers the necessary alerts automatically.

### 2. Scalability: `Servico_adicional` Strategy
* **Problem:** Initial requirements asked for checkboxes for "Window Tinting" or "Paint Protection".
* **Architectural Fix:** Instead of hardcoding boolean flags in the Sales class (which is rigid), I implemented a `Servico_adicional` association.
* **Benefit:** This allows the business to create infinite new service types (e.g., "Ceramic Coating") without changing a single line of code in the core system.

### 3. Security & Compliance: `Log_alteracao`
To satisfy **User Story #13 (Audit Trail)**, I designed a specialized Logging entity.
* **Mechanism:** Every critical state change triggers the creation of a `Log_alteracao` record containing: `Author`, `Timestamp`, and `Change_Details`.
* **Impact:** Guarantees 100% traceability and transparency for auditing purposes.

### 4. Role-Based Hierarchy (`Funcionário`)
Used **Inheritance** to enforce access control:
* **`Administrador`:** Exclusive access to `gerarRelatorios()` and critical edits.
* **`Vendedor`:** Restricted to `cadastrarVenda()`.
* **`Preparador`:** Restricted to logistics workflow (`alterarStatusVenda()`).

---

## 🛠️ Technology & Methodology

* **Modeling:** UML (Class Diagrams, Relationship Matrix).
* **Architecture Principles:** SOLID, Design Patterns (Strategy for Services, Observer for Notifications).
* **Prototyping:** Google AI Studio (used to generate a No-Code MVP for rapid requirement validation with stakeholders).

## 🚀 Key Results
* **Data Integrity:** The normalization of the `Venda` entity eliminated data redundancy.
* **Operational Efficiency:** The new workflow reduced the communication time between Sales and Garage teams.
* **Future-Proofing:** The architecture supports the easy addition of new User Roles and Service Types.

---
### 📬 Let's Connect
I love discussing System Design and Software Architecture. Feel free to reach out!

<a href="https://www.linkedin.com/in/ester-freitas-2a5abb22a"><img src="https://img.shields.io/badge/LinkedIn-FFD1DC?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
