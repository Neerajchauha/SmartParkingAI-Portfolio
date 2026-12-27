\# SmartParkingAI – Installation and Setup Guide



\## 1. Overview



This guide describes the verified development environment and configuration requirements for setting up SmartParkingAI locally.



SmartParkingAI is a Java web application built using Java Servlets, JSP, JDBC, MySQL and Apache Tomcat.



\## 2. Development Environment



| Component | Configured Version |

|---|---|

| Java | JavaSE-25 |

| Apache Tomcat | 11.0 |

| Database | MySQL |

| JDBC Driver | MySQL Connector/J 9.5.0 |

| Connection Pool | HikariCP 7.1.0 |

| IDE Configuration | Eclipse |

| Payment Integration | Razorpay |



Use compatible Java 25 and Tomcat 11 installations when reproducing the configured environment.



\## 3. Project Dependencies



The application contains the following JAR libraries under:



`src/main/webapp/WEB-INF/lib/`



| Library | Version |

|---|---|

| commons-codec | 1.11 |

| commons-lang3 | 3.4 |

| commons-text | 1.3 |

| HikariCP | 7.1.0 |

| JSON | 20231013 |

| logging-interceptor | 3.10.0 |

| mysql-connector-j | 9.5.0 |

| okhttp | 3.10.0 |

| okio | 1.14.1 |

| razorpay-java | 1.4.10 |

| slf4j-api | 2.0.20 |



These dependencies are maintained in the web application's library directory.



\## 4. Project Import



1\. Install a compatible Java Development Kit.

2\. Install Eclipse IDE with Enterprise Java and Web development support.

3\. Configure JavaSE-25 in Eclipse.

4\. Configure Apache Tomcat 11.0 as the application server.

5\. Import the SmartParkingAI project into Eclipse.

6\. Verify the Java build path and web application configuration.

7\. Verify that the required JAR dependencies are available.



The project contains Eclipse `.project` and `.classpath` configuration files.



\## 5. MySQL Database Configuration



Install and start MySQL Server.



Create the application database:



```sql

CREATE DATABASE smartparking\_db;

```



The actual database schema and required initial data must be imported separately before running the application.



The database schema import instructions and SQL script location must be confirmed from the original project before deployment.



\## 6. Environment Variables



The application reads database credentials using environment variables.



Configure the following variables on the development machine:



| Variable | Description |

|---|---|

| SMARTPARKING\_DB\_URL | MySQL JDBC connection URL |

| SMARTPARKING\_DB\_USERNAME | MySQL username |

| SMARTPARKING\_DB\_PASSWORD | MySQL password |



Example Windows CMD configuration:



```cmd

setx SMARTPARKING\_DB\_URL "jdbc:mysql://localhost:3306/smartparking\_db"

setx SMARTPARKING\_DB\_USERNAME "your\_mysql\_username"

setx SMARTPARKING\_DB\_PASSWORD "your\_mysql\_password"

```



Replace the example username and password with the actual local MySQL credentials.



Open a new terminal or restart Eclipse after setting persistent environment variables.



Never publish actual credentials in GitHub documentation or source control.



\## 7. Database Connection Pool



The application uses HikariCP through the `DBConnection` utility class.



Current connection pool configuration:



| Setting | Value |

|---|---:|

| Maximum pool size | 10 |

| Minimum idle connections | 2 |

| Connection timeout | 30 seconds |

| Idle timeout | 10 minutes |

| Maximum connection lifetime | 30 minutes |



The connection pool is initialized when a database connection is requested.



The `DatabasePoolListener` performs database resource cleanup when the web application shuts down.



\## 8. Web Application Configuration



The web application configuration is located at:



`src/main/webapp/WEB-INF/web.xml`



The deployment descriptor declares the application name and the `DatabasePoolListener`.



The project is configured for Apache Tomcat 11.0.



\## 9. Running the Application



After configuring Java, Tomcat, MySQL and the required environment variables:



1\. Open the project in Eclipse.

2\. Verify that the Java build path has no missing dependencies.

3\. Verify that MySQL is running.

4\. Confirm that the required database schema is imported.

5\. Confirm that the database environment variables are available to the Eclipse process.

6\. Add the project to the configured Tomcat 11 server.

7\. Start the Tomcat server.

8\. Open the application using its configured local context path.



The exact application URL depends on the deployed Tomcat context path and the available welcome-page configuration.



\## 10. External Integrations



Additional configuration may be required for:



\- Razorpay payment integration.

\- Razorpay webhook configuration.

\- Ollama local LLM service.

\- Map and location-related functionality.



External service credentials and configuration must be supplied securely and must not be committed to the public repository.



\## 11. Troubleshooting



\### Database connection failure



Check:



\- MySQL server status.

\- Database name.

\- JDBC URL.

\- Environment variable availability.

\- MySQL username and password.

\- MySQL Connector/J availability.



\### Missing library errors



Verify that required JAR files are present in `WEB-INF/lib/` and that the Eclipse build path is correctly configured.



\### Tomcat deployment problems



Verify Java version compatibility, Tomcat configuration, web application dependencies and deployment logs.



\### AI integration problems



Verify that the local Ollama service is installed, running and configured for the application.



\## 12. Important Notes



This guide documents the verified project configuration and setup requirements.



A complete clean-machine installation has not been independently validated using this guide. Database schema import instructions, exact context path and all external integration configurations require confirmation from the original development environment.



\---



\*\*Project:\*\* SmartParkingAI  

\*\*Developer:\*\* Neeraj Chauhan



Copyright (c) 2026 Neeraj Chauhan. All Rights Reserved.

