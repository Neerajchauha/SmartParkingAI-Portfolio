\# SmartParkingAI – System Architecture



\## 1. Overview



SmartParkingAI follows a layered Java Full Stack architecture designed to integrate parking management, intelligent recommendations, indoor navigation, booking and digital payment workflows.



The architecture separates presentation, request handling, business logic, database access and external service integrations.



\## 2. High-Level Architecture



```mermaid

flowchart TB

&#x20;   U\["Customers / Parking Owners / Admin"]

&#x20;   UI\["Presentation Layer<br/>JSP, HTML, CSS, JavaScript"]

&#x20;   C\["Controller Layer<br/>Java Servlets"]

&#x20;   S\["Service Layer<br/>Business Logic"]

&#x20;   

&#x20;   AI\["AI Integration<br/>Ollama / Local LLM"]

&#x20;   NAV\["Navigation Engine<br/>Dijkstra / BFS"]

&#x20;   PAY\["Payment Integration<br/>Razorpay"]

&#x20;   MAP\["Location Services<br/>GPS / Leaflet / OpenStreetMap"]

&#x20;   

&#x20;   DAO\["DAO Layer<br/>JDBC / HikariCP"]

&#x20;   DB\[("MySQL Database")]



&#x20;   U --> UI

&#x20;   UI --> C

&#x20;   C --> S

&#x20;   S --> AI

&#x20;   S --> NAV

&#x20;   S --> PAY

&#x20;   S --> MAP

&#x20;   S --> DAO

&#x20;   DAO --> DB

```



\## 3. Architecture Layers



\### Presentation Layer



Responsible for displaying application interfaces and collecting user input.



Technologies:

\- JSP

\- HTML5

\- CSS3

\- JavaScript



\### Controller Layer



Java Servlets handle incoming HTTP requests and coordinate application workflows.



Responsibilities:

\- Request handling.

\- Session-based authentication workflows.

\- Input processing.

\- Calling service methods.

\- Returning application responses.



\### Service Layer



Contains application business logic and coordinates different application modules.



Responsibilities:

\- Parking operations.

\- Booking workflows.

\- Slot recommendation.

\- Navigation operations.

\- Payment processing workflows.

\- AI service integration.



\### DAO Layer



The Data Access Object layer handles database communication.



Technologies:

\- JDBC

\- HikariCP

\- MySQL Connector/J



Responsibilities:

\- Database queries.

\- Data insertion and updates.

\- Retrieving application records.

\- Managing persistence operations.



\### Database Layer



MySQL stores application information such as users, parking facilities, slots, bookings and related transaction records.



\## 4. External Integrations



\### AI Integration



Ollama provides local LLM integration for AI-assisted application functionality.



\### Navigation Engine



Graph-based parking navigation uses:

\- Dijkstra's shortest-path algorithm.

\- BFS graph traversal.

\- Parking nodes, lanes, intersections and floor connectivity.



\### Payment Integration



Razorpay supports online payment workflows, payment verification and webhook event processing.



\### Location and Mapping



GPS-based location processing and geographic visualization use Leaflet.js and OpenStreetMap.



\## 5. Application User Roles



| Role | Main Responsibilities |

|---|---|

| Customer | Discover, recommend, book and manage parking |

| Parking Owner | Register and manage parking facilities |

| Administrator | Manage users, facilities and platform operations |



\## 6. Architecture Benefits



\- Separation of responsibilities.

\- Modular application development.

\- Reusable business logic.

\- Centralized database access.

\- Integration of external services.

\- Easier maintenance and future extension.



\## 7. Technology Summary



Java, Servlets, JSP, JDBC, MySQL, HikariCP, Apache Tomcat, Ollama, Leaflet.js, OpenStreetMap and Razorpay.



\---



\*\*Project:\*\* SmartParkingAI  

\*\*Developer:\*\* Neeraj Chauhan

