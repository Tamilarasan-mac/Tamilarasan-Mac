<h1 align="center">Tamilarasan R</h1>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=6DB33F&center=true&vCenter=true&width=620&lines=Java+Backend+Developer;Spring+Boot+%7C+PostgreSQL+%7C+Microservices;Secure.+Reliable.+Scalable.;Building+REST+APIs+%26+RAG+services" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17%20%7C%2021-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Spring_Boot-3.x-6DB33F?style=flat-square&logo=springboot&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/📍-Chennai%2C_India-lightgrey?style=flat-square" />
</p>

---

## `$ whoami`

```java
public class Tamilarasan implements BackendDeveloper {

    private final String role      = "Java Backend Developer";
    private final String location  = "Chennai, India";
    private final String[] stack   = {"Java 17/21", "Spring Boot", "Spring Security", "PostgreSQL", "Docker"};
    private final String[] focus   = {"REST API design", "Microservices", "Double-entry accounting", "RAG with Spring AI"};
    private final String[] learning = {"Data Structures & Algorithms", "System Design"};

    @Override
    public Application build() {
        return secure().and(reliable()).and(wellDocumented());
    }
}
```

I build secure, reliable backend systems. My work spans a multi-tenant finance platform with a double-entry accounting engine, a document Q&A service built on Spring AI, RAG and pgvector, and a Spring Cloud microservices demo.

---

## 🏗️ Architecture I Work With

```mermaid
flowchart LR
    C[Client / React] -->|HTTPS + JWT| G[API Gateway]
    G --> S1[Auth Service]
    G --> S2[Business Services]
    G --> S3[AI / RAG Service]
    S1 --> DB[(PostgreSQL)]
    S2 --> DB
    S3 --> V[(pgvector)]
    S3 --> L[LLM via Spring AI]
```

---

## 🧰 Tech Stack

| Layer | Technologies |
|---|---|
| **Languages** | ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) |
| **Frameworks** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white) ![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-6DB33F?style=flat-square&logo=spring&logoColor=white) ![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white) |
| **Architecture** | REST APIs · Microservices · Modular Monolith · JWT / RBAC |
| **AI / RAG** | ![Spring AI](https://img.shields.io/badge/Spring_AI-6DB33F?style=flat-square&logo=spring&logoColor=white) ![RAG](https://img.shields.io/badge/RAG-5A45FF?style=flat-square) ![MCP](https://img.shields.io/badge/MCP-222222?style=flat-square) |
| **Databases** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) ![pgvector](https://img.shields.io/badge/pgvector-FF0000?style=flat-square) ![H2](https://img.shields.io/badge/H2-003B57?style=flat-square) ![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=flat-square&logo=flyway&logoColor=white) |
| **DevOps & Tools** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white) ![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white) |
| **Dev Tools** | ![IntelliJ](https://img.shields.io/badge/IntelliJ_IDEA-000000?style=flat-square&logo=intellij-idea&logoColor=white) ![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat-square&logo=visual-studio-code&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white) ![pgAdmin](https://img.shields.io/badge/pgAdmin-336791?style=flat-square&logo=postgresql&logoColor=white) |

---

## 🚀 Featured Project

### [FCMS: Financial Collection Management System](https://github.com/Tamilarasan-mac/Finance-Collection-Management-Case-Study)

A full-stack finance platform for managing loans, collections and accounting, with a double-entry ledger at its core.

| | |
|---|---|
| **Backend** | Java 17 · Spring Boot 3.3.5 · Spring Security + JWT · PostgreSQL · Flyway · MapStruct · Lombok · Maven |
| **Frontend** | React 18 · TypeScript · Vite · Tailwind CSS · Axios · React Hook Form + Zod · Recharts |

**Engineering highlights**

- 🧱 **Modular monolith** with clean domain boundaries: `user` · `contact` · `loan` · `collection` · `ledger` · `journal` · `transaction` · `dashboard` · `report`
- 🔐 **Role-based access control** enforced at method level with `@PreAuthorize`
- 🧾 **Full audit trail** (`created_by`, `updated_by`, timestamps) through a shared `Auditable` base class
- 🗄️ **Versioned schema** with 9 Flyway migrations (V1–V9), validated against Hibernate using `ddl-auto: validate`
- 🔑 **Externalized secrets** via environment variables (`DB_PASSWORD`, `JWT_SECRET`)

---

## 📦 Other Projects

| Project | Description | Tech |
|---|---|---|
| **Document Q&A Service** | Ask questions over your own documents using retrieval-augmented generation | Spring AI · RAG · pgvector · PostgreSQL |
| **Microservices Demo** | Service discovery, gateway and inter-service communication | Spring Cloud · Spring Boot · Docker |

<!-- Add repo links, e.g. [Document Q&A Service](https://github.com/Tamilarasan-mac/<repo-name>) -->

---

## 🔧 What I Do

```text
├── Develop backend applications       → Java, Spring Boot
├── Design RESTful APIs                → resource modeling, validation, error handling
├── Model & query data                 → PostgreSQL, Spring Data JPA, Flyway
├── Build distributed services         → Spring Cloud microservices
├── Secure applications                → Spring Security, JWT, RBAC
├── Ship with containers               → Docker
├── Integrate AI                       → Spring AI, RAG, pgvector, MCP
└── Test & document APIs               → Postman
```

---

## 📊 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=Tamilarasan-mac&show_icons=true&theme=tokyonight&hide_border=true" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Tamilarasan-mac&layout=compact&theme=tokyonight&hide_border=true" />
</p>

---

## 📫 Let's Connect

<p align="center">
  <a href="mailto:tamilarasanrajendran@outlook.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://www.linkedin.com/in/tamilarasan-r-79640a413"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
</p>

<p align="center"><i>"Code is like magic — if you know the spell, you can build anything."</i></p>
