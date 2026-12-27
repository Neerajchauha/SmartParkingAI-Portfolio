\# SmartParkingAI – Application Demo Guide



\## 1. Project Overview



SmartParkingAI is an AI-assisted smart parking management platform developed using Java Full Stack technologies.



The application provides parking discovery, intelligent slot recommendations, online booking, payment processing, parking management and administrative monitoring through a multi-role system.



\## 2. Application User Roles



The platform supports three primary user roles:



\- \*\*Customer:\*\* Searches parking facilities, receives slot recommendations, books parking and manages parking activities.

\- \*\*Parking Owner:\*\* Manages parking facilities, parking slots and booking-related operations.

\- \*\*Administrator:\*\* Monitors platform activities, manages parking operations and views analytics and reports.



\## 3. Customer Workflow



\### Step 1: Customer Registration



\- Customer opens the application.

\- Completes the registration form.

\- Submits the required account information.



\### Step 2: Customer Login



\- Customer enters login credentials.

\- Application validates the credentials.

\- Customer accesses the dashboard.



\### Step 3: Parking Discovery



\- Customer accesses the parking discovery functionality.

\- GPS-based location information helps identify nearby parking facilities.

\- Parking facility information is displayed to the customer.



\### Step 4: Smart Slot Recommendation



\- Customer accesses the smart slot recommendation feature.

\- The application evaluates available parking information and recommendation criteria.

\- Suitable parking slots are presented to the customer.



\### Step 5: Parking Booking



\- Customer selects a suitable parking facility and slot.

\- Booking information is submitted.

\- The application processes the booking request.



\### Step 6: Online Payment



\- Customer proceeds to online payment.

\- Razorpay payment integration handles the payment process.

\- Payment information is maintained by the application.



\### Step 7: Parking Navigation



\- Customer accesses the navigation functionality.

\- Graph-based pathfinding supports route calculation inside the parking facility.

\- Dijkstra-based shortest-path logic is used for navigation.



\## 4. Parking Owner Workflow



\- Owner registers through the owner registration interface.

\- Owner accesses the available owner dashboard.

\- Owner manages parking facility information.

\- Owner manages parking slot information.

\- Owner monitors booking-related information.



\## 5. Administrator Workflow



\- Administrator accesses the admin login interface.

\- Administrator opens the admin dashboard.

\- Parking facilities and booking operations can be monitored.

\- Analytics and reports provide operational information.

\- Parking demand analysis presents historical usage-based insights.



\## 6. AI and Intelligent Features



\### Smart Slot Recommendation



Provides parking slot recommendations based on application-defined parking information and recommendation criteria.



\### AI-Assisted Features



The application includes local LLM integration using Ollama for supported AI-assisted functionality.



\### Parking Demand Analysis



The demand analysis feature uses historical weekday and hourly averages to present parking demand insights. It should not be interpreted as a trained machine-learning prediction model.



\## 7. Navigation Technology



The navigation module uses a graph-based representation of parking paths.



\- Parking nodes represent navigation points.

\- Edges represent connections between nodes.

\- Dijkstra's algorithm supports shortest-path calculation.

\- BFS is available for graph traversal where applicable.



\## 8. Payment Integration



Razorpay is integrated for online payment processing.



The application also contains webhook event handling functionality. Local synthetic webhook processing has been tested; live Razorpay dashboard delivery has not been verified.



\## 9. Technology Stack



| Component | Technology |

|---|---|

| Frontend | HTML, CSS, JavaScript, JSP |

| Backend | Java Servlets |

| Database | MySQL |

| Database Connectivity | JDBC |

| Connection Pooling | HikariCP |

| Server | Apache Tomcat |

| Maps | Leaflet, OpenStreetMap |

| AI Integration | Ollama |

| Navigation | Dijkstra, BFS |

| Payment Gateway | Razorpay |

| Version Control | Git and GitHub |



\## 10. Screenshots



Application screenshots are available in the \[SCREENSHOTS.md](../SCREENSHOTS.md) gallery.



The gallery includes customer, owner, administrator, parking and AI-related application interfaces.



\## 11. Project Status and Scope



SmartParkingAI is a locally developed application project.



The documented features represent implemented application modules and their intended workflows. External production deployment and all live third-party integrations have not been independently verified.



\## 12. Developer



\*\*Project:\*\* SmartParkingAI  

\*\*Developer:\*\* Neeraj Chauhan  

\*\*Repository:\*\* \[SmartParkingAI-Portfolio](https://github.com/Neerajchauha/SmartParkingAI-Portfolio)



\---



Copyright (c) 2026 Neeraj Chauhan. All Rights Reserved.



