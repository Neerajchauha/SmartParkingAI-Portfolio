\# SmartParkingAI – Technology Stack



\## 1. Project Overview



SmartParkingAI is a Java Full Stack smart parking management application that combines web technologies, database management, navigation algorithms, AI integration and online payment processing.



\## 2. Frontend Technologies



| Technology | Purpose |

|---|---|

| HTML5 | Web page structure |

| CSS3 | User interface styling |

| JavaScript | Client-side interactions |

| JSP | Dynamic web pages |

| Leaflet | Interactive map integration |

| OpenStreetMap | Map data and geographic visualization |



\## 3. Backend Technologies



| Technology | Purpose |

|---|---|

| Java | Core application development |

| Java Servlets | HTTP request handling |

| JDBC | Database connectivity |

| HikariCP | Database connection pooling |

| Apache Tomcat | Java web application server |



\## 4. Database



\*\*MySQL\*\*



Used for application data persistence, including user, parking, booking, payment and operational information.



JDBC provides database connectivity, while DAO classes organize database access.



\## 5. Artificial Intelligence



\*\*Ollama\*\*



Ollama provides local LLM integration for supported AI-assisted application functionality.



Related backend components include:

\- OllamaAIService

\- AIChatServlet

\- AIConversationDAO

\- AIMessageDAO

\- ParkingContextDAO



\## 6. Navigation Algorithms



\### Dijkstra's Algorithm



Used for shortest-path calculation in the graph-based parking navigation module.



\### Breadth-First Search (BFS)



Used for graph traversal functionality.



Related service classes:

\- DijkstraNavigationService

\- BFSNavigationService

\- FloorLayoutService



\## 7. Payment Integration



\*\*Razorpay\*\*



Integrated for online payment functionality.



Related components:

\- RazorpayService

\- PaymentService

\- PaymentVerificationService

\- RazorpayWebhookService



Live production webhook delivery has not been verified.



\## 8. Development and Version Control



| Tool | Purpose |

|---|---|

| Git | Version control |

| GitHub | Public project portfolio and documentation |

| Apache Tomcat | Local application execution |

| MySQL | Database management |



\## 9. Architecture Summary



The application organizes its backend using:



1\. Controller Layer

2\. Service Layer

3\. DAO Layer

4\. Model Layer

5\. Filter Layer



The frontend resources are maintained separately in the web application directory.



\## 10. Technology Integration



The technologies work together to support the following application capabilities:



\- Customer and operator management

\- Parking facility discovery

\- Smart slot recommendations

\- Parking booking

\- Online payment processing

\- Graph-based indoor navigation

\- AI-assisted functionality

\- Administrative monitoring and analytics



\## 11. Project Scope



This document describes the technology stack identified in the project structure and existing application modules. It does not claim that every integration has been independently validated in a production environment.



\---



\*\*Project:\*\* SmartParkingAI  

\*\*Developer:\*\* Neeraj Chauhan



Copyright (c) 2026 Neeraj Chauhan. All Rights Reserved.

