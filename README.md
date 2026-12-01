<h1 align="center">🏙️ SmartCity360</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Java_17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 17" />
  <img src="https://img.shields.io/badge/Jakarta_EE_10-005C9E?style=for-the-badge&logo=eclipse-ee4j&logoColor=white" alt="Jakarta EE" />
  <img src="https://img.shields.io/badge/Hibernate_6-59666C?style=for-the-badge&logo=Hibernate&logoColor=white" alt="Hibernate" />
  <img src="https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/JWT_Security-000000?style=for-the-badge&logo=json-web-tokens&logoColor=white" alt="JWT" />
  <img src="https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Chart.js" />
</p>

<p align="center">
  <strong>SmartCity360</strong> is an enterprise-grade Jakarta EE smart-city operations platform for managing complaints, zones, streetlights, energy meters, and city policies. It features strict JWT security, JMS asynchronous messaging, and robust design patterns.
</p>

---

## 📖 Overview

**SmartCity360** is a modular, full-stack smart-city management system designed to streamline municipal operations. It provides distinct, role-based dashboards and administrative workflows for Citizens, Staff, Supervisors, City Managers, and Admins.

The backend uses a modular EAR architecture with Enterprise JavaBeans (EJB) for business logic, JMS for asynchronous processing, and JPA/Hibernate for data persistence. The frontend uses JSP for server-side rendering alongside REST APIs consumed via Vanilla JavaScript.

## ✨ Key Features

- **🔐 Advanced Security:** JWT authentication, `SameSite=Strict` cookie hardening, and login throttling.
- **🏙️ City Operations:** Hierarchical zone management, power shutdown workflows, and streetlight mapping.
- **📊 Energy & Sensors:** Energy meter processing, stream-layer audits, and automated sensor polling.
- **📝 Complaint Management:** Full lifecycle submission, assignment, escalation, and timeout processing.
- **📜 Policy Engine:** Policy creation, validation, version history, rollback, and scheduled evaluations.
- **⚙️ System Architecture:** Asynchronous report generation, JMS message-driven beans, and automated EJB scheduled jobs.

## 🧠 Core Engineering Highlights

- **Modular Architecture:** Multi-module Maven EAR deployment (EJB, WAR, EAR) ensuring strict separation of concerns.
- **Asynchronous Processing:** Utilizes JMS and Message-Driven Beans for non-blocking, reliable background processing.
- **Scheduled Tasks:** EJB `@Schedule` timers handle automated background jobs (e.g., sensor polling, policy evaluations).
- **Advanced Data Structures:** Hierarchical data management using the Composite pattern.
- **Complex Rule Evaluation:** Dynamic policy enforcement using the Interpreter pattern.
- **Transactional Integrity:** JTA transaction management for critical municipal operations.

## 🧠 Design Patterns in Practice

This project utilizes enterprise design patterns to decouple logic and improve maintainability:

- **Chain of Responsibility (Complaint Escalation):** Complaints are passed through a chain of handlers (e.g., Staff → Supervisor → City Manager). If a handler cannot resolve the complaint within a timeframe, it passes the ticket up the chain.
- **Composite (Zone Hierarchy):** The `ZoneComponent` entity uses a self-referencing tree structure, allowing operations (like power shutdowns) to cascade down to all child sub-zones.
- **Flyweight (Streetlight Generation):** The `LightTypeFactory` pools shared intrinsic state (bulb wattage, color) across thousands of streetlight instances to optimize memory.
- **Decorator (Meter Streams):** Dynamically adds responsibilities to meter stream processing (such as authentication, compression, and encryption) without altering the base stream classes.
- **Interpreter (Policy Engine):** A custom Lexer and Parser evaluate city policy rules by interpreting expressions and operational logic.

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Backend** | Java 17, Jakarta EE 10, Enterprise Beans 4.0 (EJB), JAX-RS, JMS |
| **Persistence** | Hibernate 6.5, JPA 3.1, MySQL 8.0 |
| **Frontend** | JSP, HTML5, CSS3, Vanilla JS, Chart.js, JSTL 3.0 |
| **Security** | JWT (HTTP-only Cookies & Bearer Tokens), Servlet Filters |
| **Testing** | JUnit 5.11, Mockito 5.14, Arquillian 1.9, ShrinkWrap |
| **Build/Server**| Maven, GlassFish 7 |

## 📸 System Showcase

| Admin Dashboard | Energy Meter Management |
| :---: | :---: |
| <img src="assets/admin-dashboard-page.png" alt="Admin Dashboard"> | <img src="assets/admin-energymeter-page.png" alt="Energy Meter"> |

| Citizen Complaint Portal | Administrative Reports |
| :---: | :---: |
| <img src="assets/citizen-complaint-page.png" alt="Citizen Portal"> | <img src="assets/admin-reports-page.png" alt="Reports"> |

## 🗄️ Database Schema

The application utilizes a highly relational MySQL schema managed via JPA/Hibernate. Key entity relationships include:

- **Users & Auth:** `User` (many-to-many with `Role`), `AuditLog`
- **City Infrastructure:** `Zone` (self-referencing hierarchy), `Sensor`, `Streetlight`
- **Energy Grid:** `EnergyMeter`, `MeterReading`, `MeterStreamLayer`
- **Operations:** `Complaint`, `ComplaintEscalation`, `EscalationPolicy`
- **Governance:** `CityPolicy`, `PolicyHistory`, `PolicyEvaluation`

**Entity-Relationship Diagram:**
<p align="center">
  <img src="assets/er-diagram.png" width="800" alt="ER Diagram">
</p>

## 🏗️ System Architecture

The application follows a classic N-Tier Enterprise architecture deployed as an EAR file.

**Architecture Diagram:**
<p align="center">
  <img src="assets/architecture-diagram.png" width="800" alt="Architecture Diagram">
</p>

1. **Client Layer:** JSP pages (server-side rendered) and Vanilla JS making `fetch()` requests. 
2. **API Layer (WAR):** JAX-RS endpoints exposed under `/api`, protected by JWT Filters. *Note: HTTP-only cookies with `SameSite=Strict` are used for standard browser authentication, while Bearer tokens are supported for stateless API clients.*
3. **Business Layer (EJB):** Stateless session beans handle logic, scheduled jobs, and JMS messaging. 
4. **Persistence Layer:** Object-relational mapping to a MySQL database using Hibernate.

**Project Module Structure:**
<p align="center">
  <img src="assets/project-structure.png" width="400" alt="Project Structure">
</p>

## 🧪 Testing

Integration and unit testing is a core part of this architecture:
- **JUnit & Mockito:** Used to test business logic, service methods, and DAO operations in isolation.
- **Arquillian & ShrinkWrap:** Used to deploy the application to GlassFish for true integration testing (using `*IT` naming conventions), verifying backend EJB behavior and database transactions without mocking the container.

## ⚙️ Setup & Installation

### Prerequisites
- **JDK 17**
- **Apache Maven**
- **GlassFish 7**
- **MySQL Server 8.x**

### 1. Database Setup
1. Create a MySQL database named `smartcity360`.
2. Execute the SQL scripts located in `smartcity360-parent/documentation/database/` to generate the schema and seed data.

### 2. GlassFish Configuration
1. Start your GlassFish 7 server.
2. Open the GlassFish Admin Console.
3. Create a JDBC Connection Pool and JDBC Resource named `jdbc/smartcity360DB`.
4. Set the database credentials in the pool properties.

### 3. Build & Deploy
1. Clone the repository.
2. Run `mvn clean install` from the project root to build the EJB, WAR, and EAR modules.
3. Deploy the generated `.ear` file (located in `smartcity360-ear/target/`) to GlassFish.

### 4. Initial Configuration
Upon first launch, an initial Admin account is seeded in the database. Check the seed SQL script for the default credentials to log into the admin dashboard.

> ⚠️ **Security Warning:** The default admin credentials are for local development only. If deploying to a public server, immediately change the default password and ensure all seeded accounts are updated.

## 🚀 Future Enhancements

- [ ] **Security:** Implement CSRF tokens for state-changing requests (current protection relies on `SameSite=Strict` cookies).
- [ ] **Security:** Implement `@RolesAllowed` annotations for declarative role-based access control at the EJB layer.
- [ ] Migrate the frontend from JSP to a modern framework like React or Angular.
- [ ] Implement WebSockets for live, server-pushed dashboard updates.
- [ ] Integrate a real-time GIS map for zone visualization.
- [ ] Add an IoT gateway adapter to ingest real-time hardware sensor data.

## 👨‍💻 Author

**Himansu Nethsara Ranasinghe**
- 🎓 BSc (Hons) Software Engineering Undergraduate (JIAT / BCU)
- 🔗 [LinkedIn](https://www.linkedin.com/in/himansu-nethsara/)
- 🐙 [GitHub](https://github.com/HimansuNethsara)