# 🔗 Database Integration Using API Gateway (Oracle + SQL Server)

## 🧩 Problem Statement

We have two different databases:
- **Oracle Database**
- **Microsoft SQL Server**

The goal is to **integrate data from both databases** and present them as a **unified view** via Oracle, such that:
1. All data appears to come from Oracle.
2. Any new data (from Oracle or SQL Server) is **saved back to Oracle**.
3. The integration layer ensures consistency, scalability, and security.

---

## 🎯 Objective

Build an integration solution that:
- Combines data from **Oracle** and **SQL Server**.
- Routes all read and write operations through **Oracle**.
- Uses an **API Gateway** and **Microservices Architecture** for clean separation and scalability.

---

## 🏗️ System Architecture

### Components:
1. **API Gateway**
   - Acts as a single entry point for all client requests.
   - Routes requests to the appropriate microservice (Oracle or SQL Server).
   - Handles authentication, logging, rate limiting, and monitoring.

2. **Oracle Microservice**
   - Responsible for CRUD operations on Oracle Database.
   - Exposes RESTful endpoints (e.g., `/oracle/get`, `/oracle/add`, `/oracle/update`).

3. **SQL Server Microservice**
   - Fetches and processes data from SQL Server.
   - Sends the data to Oracle service for synchronization.

4. **Synchronization Layer (Integration Service)**
   - Combines responses from both databases.
   - Ensures data consistency and conflict resolution.
   - Pushes final data to Oracle.

---

## ⚙️ Step-by-Step Implementation Guide

### 🥇 Step 1: Setup Databases
- Create Oracle and SQL Server databases.
- Ensure network connectivity between them.
- Create sample tables with similar structures (e.g., `Users`, `Orders`).

### 🥈 Step 2: Build Microservices
- Use **.NET 8 / ASP.NET Core Web API** for both services.
- Example projects:
  - `OracleService` → connects to Oracle DB.
  - `SqlServerService` → connects to SQL Server DB.

Each exposes REST endpoints for:
```http
GET /data
POST /data
PUT /data/{id}
DELETE /data/{id}
```

### 🥉 Step 3: Implement API Gateway
- Use **Ocelot** (if in .NET ecosystem) or **Kong / NGINX / AWS API Gateway**.
- Define routing rules in `ocelot.json` (example for .NET):

```json
{
  "Routes": [
    {
      "DownstreamPathTemplate": "/data",
      "DownstreamScheme": "http",
      "DownstreamHostAndPorts": [
        { "Host": "localhost", "Port": 7001 }
      ],
      "UpstreamPathTemplate": "/oracle/data",
      "UpstreamHttpMethod": [ "GET", "POST" ]
    },
    {
      "DownstreamPathTemplate": "/data",
      "DownstreamScheme": "http",
      "DownstreamHostAndPorts": [
        { "Host": "localhost", "Port": 7002 }
      ],
      "UpstreamPathTemplate": "/sql/data",
      "UpstreamHttpMethod": [ "GET" ]
    }
  ]
}
```

---

### 🧩 Step 4: Create Integration Service
- Create a background service or controller in the Gateway layer to:
  - Fetch data from both Oracle and SQL microservices.
  - Merge and transform the results.
  - Send unified data to Oracle.

Example (simplified):
```csharp
var oracleData = await oracleService.GetAsync("api/data");
var sqlData = await sqlService.GetAsync("api/data");
var unified = oracleData.Concat(sqlData);
await oracleService.SaveAsync(unified);
```

---

### 🪄 Step 5: Data Synchronization
- Use scheduled background tasks (e.g., **Hangfire** or **Quartz.NET**) to:
  - Periodically pull data from SQL.
  - Check for updates.
  - Push back to Oracle.

---

### 🔒 Step 6: Add Security & Logging
- Secure APIs using JWT Authentication.
- Implement centralized logging using **Serilog** or **ELK Stack**.
- Monitor requests and health using **Prometheus + Grafana**.

---

## 🧠 Technologies Used
| Component | Technology |
|------------|-------------|
| API Gateway | Ocelot / Kong / NGINX |
| Oracle Microservice | ASP.NET Core 8 + Oracle.ManagedDataAccess |
| SQL Microservice | ASP.NET Core 8 + Microsoft.Data.SqlClient |
| Integration | REST / HTTP / JSON |
| Security | JWT / HTTPS |
| Logging | Serilog / ELK |
| Scheduling | Hangfire / Quartz.NET |

---

## 🚀 Expected Outcome
✅ Unified view of data via Oracle  
✅ Centralized API access through Gateway  
✅ Decoupled microservices for scalability  
✅ Secure, maintainable, and extensible architecture  

---

## 🧾 Example Workflow

1. **Client** → sends request to **API Gateway**  
2. **Gateway** → routes request to Oracle + SQL microservices  
3. **Integration Service** → merges results  
4. **Gateway** → sends unified response to client  
5. **Any Insert/Update** → stored directly in Oracle  

---

## 📘 Future Improvements
- Add **GraphQL layer** for flexible data queries.  
- Use **message queues (RabbitMQ/Kafka)** for async sync.  
- Add **cache layer (Redis)** for performance boost.  

---

## 👨‍💻 Author
**Muhammed Tallat**  
Full Stack Developer (.NET & SQL)  
[GitHub](https://github.com/MhmdTalat) | [LinkedIn](https://www.linkedin.com/in/muhammed-tallat-a440881b7/)
