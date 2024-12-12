### Prerequisites

Before starting, ensure you have the following software installed:

1. **Java 21** or higher  
- Download from the [official website](https://www.oracle.com/java/technologies/javase-jdk21-downloads.html).

2. **Node.js**  
- Download from the [official website](https://nodejs.org/).

3. **PostgreSQL**  
- Install PostgreSQL from the [official website](https://www.postgresql.org/download/).
- Configure the Database:  
     - Ensure you have PostgreSQL running on your machine.
     - Create a new database named `farmer_market_database`:
     - Update the `application.properties` file (located in the backend) with your database credentials (host, port, username, password, etc.).

4. **Maven**  
- Install Maven from the [official website](https://maven.apache.org/) to manage dependencies and build the backend.

---

### Clone the Repository

To get started, clone the repository and navigate into the project folder:

```bash
 git clone git@github.com:isd-soft/farmers-marketplace.git
 cd farmers-marketplace
```
---

### Backend Setup (Folder: isd-farmers-market)
1. Navigate to the Backend Directory
```bash
 cd isd-farmers-market
 ```
2. Update the src/main/resources/application.properties file to reflect your local PostgreSQL database setup
```bash
 spring.datasource.url=jdbc:postgresql://localhost:5432/farmer_market_database
 spring.datasource.username=your_username
 spring.datasource.password=your_password
```
3. Build the project using Maven
```bash
 mvn clean install
 ```
4. Start the Spring Boot application
```bash
 mvn spring-boot:run
 ```

---

 ### Frontend Setup (Folder: farmers-market-frontend)  
 1. Navigate to the Frontend Directory
 ```bash
 cd farmers-market-frontend
  ```
 2. Install Dependencies
```bash
 npm install
  ```
 3. Run the Frontend
```bash
 npm run dev
  ```
---

### Troubleshooting
If you encounter issues, ensure that:
- PostgreSQL is running and accessible on the correct port.
- Database credentials in application.properties are correct.
- Dependencies are installed for both the backend and frontend.