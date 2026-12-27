\# SmartParkingAI – Project File Structure



\## 1. Overview



SmartParkingAI follows a layered Java web application structure. The application separates request handling, business logic, database operations, data models, common utilities and web resources.



\## 2. Root Directory Structure



```text

SmartParkingAI/

├── .settings/

├── build/

└── src/

&#x20;   └── main/

&#x20;       ├── java/

&#x20;       │   └── com/smartparking/

&#x20;       │       ├── controller/

&#x20;       │       ├── dao/

&#x20;       │       ├── filter/

&#x20;       │       ├── listener/

&#x20;       │       ├── model/

&#x20;       │       ├── service/

&#x20;       │       ├── test/

&#x20;       │       └── utility/

&#x20;       └── webapp/

&#x20;           ├── css/

&#x20;           ├── images/

&#x20;           ├── js/

&#x20;           ├── jsp/

&#x20;           ├── META-INF/

&#x20;           └── WEB-INF/

&#x20;               └── lib/

```



\## 3. Backend Packages



| Package | Responsibility |

|---|---|

| controller | Handles incoming application requests through controllers and Servlets. |

| dao | Contains the Data Access Object layer for database operations. |

| filter | Organizes request filtering and access-control functionality. |

| listener | Contains application lifecycle or event listener components. |

| model | Represents application data and business entities. |

| service | Organizes business logic and application operations. |

| test | Contains testing-related classes. |

| utility | Provides shared utility functionality. |



\## 4. Frontend Structure



The frontend resources are maintained inside `src/main/webapp/`.



| Directory | Responsibility |

|---|---|

| css | Application styling and visual presentation. |

| images | Images and graphical resources. |

| js | Client-side JavaScript functionality. |

| jsp | JavaServer Pages used for application interfaces. |

| META-INF | Web application metadata resources. |

| WEB-INF | Protected web application resources and configuration. |

| WEB-INF/lib | Libraries and JAR dependencies packaged with the application. |



\## 5. Build Directory



The `build/` directory contains compiled application output.



The `build/classes/` directory mirrors the Java package structure and contains compiled class files.



These are generated build artifacts, not the primary source-code location.



\## 6. Application Architecture



The project structure supports separation of responsibilities:



1\. Controller layer – receives and coordinates application requests.

2\. Service layer – manages business operations.

3\. DAO layer – handles database access.

4\. Model layer – represents application data.

5\. Utility layer – provides shared functionality.

6\. Web layer – contains JSP pages and frontend resources.



\## 7. Source Code and Portfolio Visibility



The complete application source code is maintained separately from this public portfolio repository.



This document presents the project's organization for technical review without publishing private implementation files.



\---



\*\*Project:\*\* SmartParkingAI  

\*\*Developer:\*\* Neeraj Chauhan  

\*\*Technology:\*\* Java Full Stack, JSP, Servlets and MySQL



Copyright (c) 2026 Neeraj Chauhan. All Rights Reserved.



