\# SmartParkingAI – Database Design



\## 1. Overview



SmartParkingAI uses MySQL as its relational database management system.



The database provides persistent storage for application users, parking facilities, parking slots, bookings, payment-related records and operational information.



The Java application communicates with MySQL using JDBC and HikariCP connection pooling through its DAO layer.



\## 2. Database Architecture



```mermaid

flowchart TB

&#x20;   APP\["Java Servlet Application"]

&#x20;   SERVICE\["Service Layer"]

&#x20;   DAO\["DAO Layer"]

&#x20;   POOL\["HikariCP Connection Pool"]

&#x20;   DB\[("MySQL Database")]



&#x20;   APP --> SERVICE

&#x20;   SERVICE --> DAO

&#x20;   DAO --> POOL

&#x20;   POOL --> DB

```



\## 3. Database Configuration



Database connectivity is configured using environment variables.



```text

SMARTPARKING\_DB\_URL

SMARTPARKING\_DB\_USERNAME

SMARTPARKING\_DB\_PASSWORD

```



Sensitive credentials are maintained outside the public repository.



\## 4. Main Data Domains



\### User Management

Stores information related to registered customers, parking owners, operators and administrators.



\### Parking Facility Management

Maintains parking facility information, location details and operational status.



\### Parking Slot Management

Represents parking slots, their identifiers, availability and facility associations.



\### Booking Management

Maintains parking reservation information and booking status.



\### Parking Session Management

Supports parking session-related operational records.



\### Payment Management

Stores payment-related transaction information and references.



\### Navigation Management

Supports parking layout representation using navigation nodes, paths, floors and slot associations.



\### AI and Analytics

Supports application insights and parking demand analysis using available operational data.



\## 5. Database Access Pattern



The application follows a layered database access approach:



1\. Controller receives a request.

2\. Service layer applies business logic.

3\. DAO layer executes database operations.

4\. HikariCP manages database connections.

5\. MySQL stores or returns the requested information.

6\. Results are returned through the application layers.



\## 6. Data Integrity and Security



Important database design considerations include:



\- Primary keys for record identification.

\- Foreign keys for relational integrity where configured.

\- Appropriate data types.

\- Controlled database access.

\- Parameterized SQL queries.

\- Externalized database credentials.

\- Connection pooling.



\## 7. Future Database Expansion



Potential enhancements include:



\- Advanced parking occupancy history.

\- Historical demand analytics.

\- Multi-city facility support.

\- EV charging records.

\- Advanced transaction reconciliation.

\- Optimized reporting and indexing.



\---



\*\*Project:\*\* SmartParkingAI  

\*\*Database:\*\* MySQL  

\*\*Developer:\*\* Neeraj Chauhan

