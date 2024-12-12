### System Architecture:

From a technical perspective, the application is a distributed system based on the **Client-Server** architecture. The server side provides resources and services that can be accessed by a large number of distributed clients.

![client-server_model_1253 (3)](https://github.com/user-attachments/assets/b84d8be9-7209-47bc-8672-742969cfacc5)

Clients initiate interactions with the server by invoking its services as needed and waiting for the results of those requests.
Communication between these two components is facilitated through a REST API, while the data is securely stored in a database.

---

### Technology Stack

- [![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F.svg?style=for-the-badge&logo=spring-boot&logoColor=white)](https://spring.io/projects/spring-boot) For building the backend REST API.
- [![PrimeVue](https://img.shields.io/badge/PrimeVue-42b983.svg?style=for-the-badge&logo=vue.js&logoColor=white)](https://primevue.org/) For building responsive frontend UI.
- [![Node.js](https://img.shields.io/badge/Node.js-339933.svg?style=for-the-badge&logo=node.js&logoColor=white)](https://nodejs.org/) For backend functionalities supporting the frontend.
- [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791.svg?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/) For relational data storage (user, category, product, and order data).
- [![Docker](https://img.shields.io/badge/Docker-2496ED.svg?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/) For containerizing the app.
- [![Maven](https://img.shields.io/badge/Maven-C71A36.svg?style=for-the-badge&logo=apache-maven&logoColor=white)](https://maven.apache.org/) For project build and dependency management.
- [![Flyway](https://img.shields.io/badge/Flyway-4B7BEC.svg?style=for-the-badge&logo=flyway&logoColor=white)](https://flywaydb.org/) For database versioning and migrations.
- [![Swagger](https://img.shields.io/badge/Swagger-4CAF50.svg?style=for-the-badge&logo=swagger&logoColor=white)](https://swagger.io/) For API documentation and interactive testing.

---

### Security Measures
Authentication and Authorization: Role-based access control is implemented using JSON Web Tokens (JWT). Roles such as "admin," "customer," and "farmer" are assigned to ensure proper access to resources based on the user's role.

Session Management: User sessions are managed using JWTs with expiration policies. Refresh tokens are implemented to allow users to extend their session securely without requiring them to log in again.

Data Encryption: Spring Security is used to implement encryption, ensuring that data stored in the database and exchanged over the network is protected against unauthorized access.

Validation: Input validation is performed to ensure that all incoming data is clean, safe, and secure.

---

### Testing and Monitoring
Testing: A comprehensive testing strategy is employed, including unit tests (JUnit) to validate individual components and integration tests to ensure that different parts of the system work together seamlessly. 