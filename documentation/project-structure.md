\# SmartParkingAI – Java Project Structure



\## 1. Overview



SmartParkingAI is organized using a layered Java web application architecture. The Java source code is grouped into packages according to application responsibilities.



\*\*Base package:\*\* `com.smartparking`



\*\*Source directory:\*\* `src/main/java`



\## 2. Package Summary



| Package | Classes | Responsibility |

|---|---:|---|

| controller | 35 | HTTP requests and application workflows |

| dao | 23 | Database access operations |

| service | 17 | Business logic and processing |

| filter | 4 | Authentication and authorization filters |

| model | 12 | Application data models |

| test | 16 | Application and component tests |

| utility | 5 | Configuration, security and database utilities |

| listener | 0 | Reserved for application listeners |

| \*\*Total\*\* | \*\*112\*\* | \*\*Java classes\*\* |



\## 3. Complete Java Package Structure



```text

src/main/java/

└── com/smartparking/

&#x20;   ├── controller/

&#x20;   │   ├── AdminAIInsightsServlet.java

&#x20;   │   ├── AdminDashboardServlet.java

&#x20;   │   ├── AdminFacilityApprovalServlet.java

&#x20;   │   ├── AdminOperatorApprovalServlet.java

&#x20;   │   ├── AIChatServlet.java

&#x20;   │   ├── BookingServlet.java

&#x20;   │   ├── CancelBookingServlet.java

&#x20;   │   ├── CheckInServlet.java

&#x20;   │   ├── CustomerManagementServlet.java

&#x20;   │   ├── InvoiceServlet.java

&#x20;   │   ├── LiveTrackingServlet.java

&#x20;   │   ├── LoginServlet.java

&#x20;   │   ├── LogoutServlet.java

&#x20;   │   ├── ManageFloorsServlet.java

&#x20;   │   ├── ManageParkingSlotsServlet.java

&#x20;   │   ├── ManagePricingServlet.java

&#x20;   │   ├── ManageUsersServlet.java

&#x20;   │   ├── MyBookingsServlet.java

&#x20;   │   ├── NearbyParkingServlet.java

&#x20;   │   ├── NearbyPlacesServlet.java

&#x20;   │   ├── OperatorDashboardServlet.java

&#x20;   │   ├── OperatorFacilityServlet.java

&#x20;   │   ├── OperatorLoginServlet.java

&#x20;   │   ├── OperatorRegisterServlet.java

&#x20;   │   ├── OperatorSlotServlet.java

&#x20;   │   ├── ParkingDemandServlet.java

&#x20;   │   ├── ParkingMarketplaceServlet.java

&#x20;   │   ├── ParkingSessionServlet.java

&#x20;   │   ├── ParkingSlotServlet.java

&#x20;   │   ├── PaymentServlet.java

&#x20;   │   ├── PaymentVerificationServlet.java

&#x20;   │   ├── RazorpayWebhookServlet.java

&#x20;   │   ├── RegisterServlet.java

&#x20;   │   ├── SmartSlotRecommendationServlet.java

&#x20;   │   └── UpdateSlotServlet.java

&#x20;   │

&#x20;   ├── dao/

&#x20;   │   ├── AdminAIInsightsDAO.java

&#x20;   │   ├── AdminDashboardDAO.java

&#x20;   │   ├── AdminParkingSlotDAO.java

&#x20;   │   ├── AdminUserDAO.java

&#x20;   │   ├── AIConversationDAO.java

&#x20;   │   ├── AIMessageDAO.java

&#x20;   │   ├── BookingDAO.java

&#x20;   │   ├── MarketplaceDAO.java

&#x20;   │   ├── NearbyPlacesDAO.java

&#x20;   │   ├── OperatorDAO.java

&#x20;   │   ├── OperatorDocumentDAO.java

&#x20;   │   ├── OperatorFacilityDAO.java

&#x20;   │   ├── OwnerPayoutDAO.java

&#x20;   │   ├── ParkingContextDAO.java

&#x20;   │   ├── ParkingDemandDAO.java

&#x20;   │   ├── ParkingFloorDAO.java

&#x20;   │   ├── ParkingPricingDAO.java

&#x20;   │   ├── ParkingSlotDAO.java

&#x20;   │   ├── PaymentDAO.java

&#x20;   │   ├── RazorpayWebhookDAO.java

&#x20;   │   ├── ReportsAnalyticsDAO.java

&#x20;   │   ├── SmartSlotRecommendationDAO.java

&#x20;   │   └── UserDAO.java

&#x20;   │

&#x20;   ├── filter/

&#x20;   │   ├── AdminAuthorizationFilter.java

&#x20;   │   ├── ApprovedFacilityFilter.java

&#x20;   │   ├── AuthenticationFilter.java

&#x20;   │   └── OperatorAuthorizationFilter.java

&#x20;   │

&#x20;   ├── model/

&#x20;   │   ├── AdminAIInsights.java

&#x20;   │   ├── AIConversation.java

&#x20;   │   ├── Booking.java

&#x20;   │   ├── MarketplaceFacility.java

&#x20;   │   ├── NearbyPlace.java

&#x20;   │   ├── OperatorFacility.java

&#x20;   │   ├── OwnerPayout.java

&#x20;   │   ├── ParkingFloor.java

&#x20;   │   ├── ParkingOperator.java

&#x20;   │   ├── ParkingSlot.java

&#x20;   │   ├── Payment.java

&#x20;   │   └── User.java

&#x20;   │

&#x20;   ├── service/

&#x20;   │   ├── BFSNavigationService.java

&#x20;   │   ├── BookingService.java

&#x20;   │   ├── DijkstraNavigationService.java

&#x20;   │   ├── FloorLayoutService.java

&#x20;   │   ├── GeoLocationService.java

&#x20;   │   ├── LiveTrackingService.java

&#x20;   │   ├── MarketplaceService.java

&#x20;   │   ├── NearbyPlacesService.java

&#x20;   │   ├── OllamaAIService.java

&#x20;   │   ├── OperatorRegistrationService.java

&#x20;   │   ├── ParkingDemandService.java

&#x20;   │   ├── ParkingPricingService.java

&#x20;   │   ├── PaymentService.java

&#x20;   │   ├── PaymentVerificationService.java

&#x20;   │   ├── RazorpayService.java

&#x20;   │   ├── RazorpayWebhookService.java

&#x20;   │   └── SmartSlotRecommendationService.java

&#x20;   │

&#x20;   ├── test/

&#x20;   │   ├── AllParkingSlotsRouteTest.java

&#x20;   │   ├── AutomaticIndoorRouteTest.java

&#x20;   │   ├── BFSTest.java

&#x20;   │   ├── BookingDAOConcurrentTest.java

&#x20;   │   ├── BookingDAOErrorTest.java

&#x20;   │   ├── BookingDAOTest.java

&#x20;   │   ├── CombinedIndoorRouteTest.java

&#x20;   │   ├── DijkstraCoordinateTest.java

&#x20;   │   ├── DijkstraEntranceTest.java

&#x20;   │   ├── DijkstraTest.java

&#x20;   │   ├── FloorLayoutTest.java

&#x20;   │   ├── IndoorRouteAPITest.java

&#x20;   │   ├── MainEntranceRouteTest.java

&#x20;   │   ├── OllamaConnectionTest.java

&#x20;   │   ├── ParkingSlotDAOTest.java

&#x20;   │   └── PricingTest.java

&#x20;   │

&#x20;   └── utility/

&#x20;       ├── AppConfig.java

&#x20;       ├── CsrfTokenUtil.java

&#x20;       ├── DatabasePoolListener.java

&#x20;       ├── DBConnection.java

&#x20;       └── PasswordUtil.java

```



\## 4. Package Responsibilities



\### controller

Contains Java Servlets responsible for handling incoming HTTP requests and coordinating application workflows.



\### dao

Contains Data Access Objects responsible for database operations through JDBC.



\### service

Contains business logic, application processing, navigation, parking recommendations, payment workflows and AI integration.



\### filter

Contains request filters for authentication and role-based access checks.



\### model

Contains Java classes representing application data and domain objects.



\### test

Contains test classes for booking, navigation, parking slots, pricing and AI connectivity.



\### utility

Contains shared configuration, database connection management, CSRF utilities and password utilities.



\### listener

Currently empty in the observed source tree. The application listener implementation is located in the utility package.



\## 5. Source Code Visibility



This document intentionally publishes package names, class names and project organization only.



The actual Java implementation and private application source files are maintained separately and are not included in this public portfolio repository.





\---



\## 6. Frontend and Web Application Structure



The web application resources are organized under `src/main/webapp`.



\### Web Application Directory



```text

src/main/webapp/

│

├── index.jsp

│

├── css/

│

├── images/

│

├── js/

│

├── jsp/

│   ├── admin-ai-insights.jsp

│   ├── admin-dashboard.jsp

│   ├── admin-facility-approvals.jsp

│   ├── admin-login.jsp

│   ├── admin-operator-approvals.jsp

│   ├── ai-chat.jsp

│   ├── booking.jsp

│   ├── customer-management.jsp

│   ├── dashboard.jsp

│   ├── invoice.jsp

│   ├── live-tracking.jsp

│   ├── login.jsp

│   ├── manage-floors.jsp

│   ├── manage-parking-slots-fixed.jsp

│   ├── manage-parking-slots.jsp

│   ├── manage-pricing.jsp

│   ├── manage-users.jsp

│   ├── my-bookings.jsp

│   ├── nearby-parking.jsp

│   ├── operator-add-facility.jsp

│   ├── operator-dashboard.jsp

│   ├── operator-login.jsp

│   ├── operator-register.jsp

│   ├── parking-demand.jsp

│   ├── parking-marketplace.jsp

│   ├── parking-slots.jsp

│   ├── payment.jsp

│   ├── register.jsp

│   └── smart-slot-recommendation.jsp

│

├── META-INF/

│   └── MANIFEST.MF

│

└── WEB-INF/

&#x20;   ├── web.xml

&#x20;   └── lib/

&#x20;       ├── commons-codec-1.11.jar

&#x20;       ├── commons-lang3-3.4.jar

&#x20;       ├── commons-text-1.3.jar

&#x20;       ├── HikariCP-7.1.0.jar

&#x20;       ├── json-20231013.jar

&#x20;       ├── logging-interceptor-3.10.0.jar

&#x20;       ├── mysql-connector-j-9.5.0.jar

&#x20;       ├── okhttp-3.10.0.jar

&#x20;       ├── okio-1.14.1.jar

&#x20;       ├── razorpay-java-1.4.10.jar

&#x20;       └── slf4j-api-2.0.20.jar

```



\### Frontend Responsibilities



| Directory / File | Responsibility |

|---|---|

| `index.jsp` | Web application entry page |

| `jsp/` | Application user interface pages |

| `css/` | Stylesheet resource directory |

| `js/` | JavaScript resource directory |

| `images/` | Image and visual asset directory |

| `WEB-INF/web.xml` | Web application deployment configuration |

| `WEB-INF/lib/` | Application library dependencies |

| `META-INF/` | Application metadata |



\### JSP Module Organization



The JSP directory contains interfaces for:



\- Customer registration, login and dashboard.

\- Parking discovery and smart recommendations.

\- Booking, invoice and payment.

\- Live tracking and parking demand.

\- Operator registration and management.

\- Administrator dashboard and approvals.

\- AI chat and insights.



\---



\## 7. Application Dependencies



The application includes 11 JAR libraries under `WEB-INF/lib`, covering database connectivity, connection pooling, HTTP communication, JSON processing, logging and Razorpay integration.



The dependency filenames are listed here for architectural transparency. The actual library files are not included in this public portfolio documentation.



