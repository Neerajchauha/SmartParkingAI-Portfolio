\# SmartParkingAI – API and Module Architecture



\## 1. Introduction



SmartParkingAI is a Java-based smart parking management platform designed around a layered web application architecture.



The backend is organized into Controller, Service, DAO and Filter packages. These packages separate request handling, business operations, database access and request security responsibilities.



This document describes the verified backend package structure and module inventory.



\## 2. Backend Architecture



The application follows this high-level organization:



```text

Frontend (JSP, HTML, CSS, JavaScript)

&#x20;                |

&#x20;                v

&#x20;      Controller Layer

&#x20;         35 Servlets

&#x20;                |

&#x20;                v

&#x20;        Service Layer

&#x20;         17 Services

&#x20;                |

&#x20;                v

&#x20;          DAO Layer

&#x20;          23 DAOs

&#x20;                |

&#x20;                v

&#x20;         MySQL Database

```



Request filtering is organized separately in the Filter package.



\## 3. Controller Layer



The Controller package contains 35 Servlet classes.



\### Authentication

\- LoginServlet

\- LogoutServlet

\- RegisterServlet



\### Customer and Booking

\- CustomerManagementServlet

\- BookingServlet

\- CancelBookingServlet

\- MyBookingsServlet

\- CheckInServlet

\- InvoiceServlet



\### Parking Discovery

\- NearbyParkingServlet

\- NearbyPlacesServlet

\- ParkingMarketplaceServlet



\### Smart Recommendation

\- SmartSlotRecommendationServlet



\### Navigation and Tracking

\- LiveTrackingServlet



\### Parking Management

\- ManageFloorsServlet

\- ManageParkingSlotsServlet

\- ManagePricingServlet

\- ParkingSlotServlet

\- UpdateSlotServlet



\### Operator Management

\- OperatorDashboardServlet

\- OperatorLoginServlet

\- OperatorRegisterServlet

\- OperatorFacilityServlet

\- OperatorSlotServlet



\### Payment

\- PaymentServlet

\- PaymentVerificationServlet

\- RazorpayWebhookServlet



\### Administration and Analytics

\- AdminDashboardServlet

\- AdminFacilityApprovalServlet

\- AdminOperatorApprovalServlet

\- ManageUsersServlet

\- AdminAIInsightsServlet

\- ParkingDemandServlet

\- AIChatServlet



\## 4. Service Layer



The Service package contains 17 classes.



| Service | Module |

|---|---|

| BookingService | Booking |

| SmartSlotRecommendationService | Slot recommendation |

| DijkstraNavigationService | Shortest-path navigation |

| BFSNavigationService | Graph traversal |

| FloorLayoutService | Floor layout |

| GeoLocationService | Geolocation |

| LiveTrackingService | Tracking |

| MarketplaceService | Marketplace |

| NearbyPlacesService | Nearby places |

| OllamaAIService | AI integration |

| ParkingDemandService | Demand analysis |

| OperatorRegistrationService | Operator registration |

| ParkingPricingService | Pricing |

| PaymentService | Payment |

| PaymentVerificationService | Payment verification |

| RazorpayService | Razorpay integration |

| RazorpayWebhookService | Webhook processing |



\## 5. DAO Layer



The DAO package contains 23 classes.



\### User and Administration

\- UserDAO

\- AdminUserDAO

\- AdminDashboardDAO

\- AdminParkingSlotDAO

\- AdminAIInsightsDAO



\### Booking and Parking

\- BookingDAO

\- ParkingSlotDAO

\- ParkingFloorDAO

\- ParkingPricingDAO



\### Operator and Marketplace

\- OperatorDAO

\- OperatorDocumentDAO

\- OperatorFacilityDAO

\- MarketplaceDAO

\- OwnerPayoutDAO



\### Payment

\- PaymentDAO

\- RazorpayWebhookDAO



\### AI and Analytics

\- AIConversationDAO

\- AIMessageDAO

\- ParkingContextDAO

\- ParkingDemandDAO

\- ReportsAnalyticsDAO

\- SmartSlotRecommendationDAO



\### Nearby Places

\- NearbyPlacesDAO



\## 6. Security and Request Filters



The Filter package contains four classes:



| Filter | Responsibility indicated by class name |

|---|---|

| AuthenticationFilter | Authentication-related request filtering |

| AdminAuthorizationFilter | Admin authorization filtering |

| OperatorAuthorizationFilter | Operator authorization filtering |

| ApprovedFacilityFilter | Approved-facility access filtering |



These filters form a separate request-filtering and access-control layer.



\## 7. Navigation Module



The navigation package includes:



\- DijkstraNavigationService

\- BFSNavigationService

\- FloorLayoutService



Dijkstra-based shortest-path calculation supports indoor parking navigation. BFS provides graph traversal functionality.



\## 8. AI Module



The AI-related backend components include:



\- OllamaAIService

\- AIChatServlet

\- AIConversationDAO

\- AIMessageDAO

\- ParkingContextDAO

\- AdminAIInsightsServlet

\- AdminAIInsightsDAO



Ollama is used for local LLM integration in supported AI functionality.



\## 9. Payment Module



Payment-related components include:



\- PaymentServlet

\- PaymentVerificationServlet

\- RazorpayWebhookServlet

\- PaymentService

\- PaymentVerificationService

\- RazorpayService

\- RazorpayWebhookService

\- PaymentDAO

\- RazorpayWebhookDAO



Razorpay integration supports the application's online payment workflow.



Local synthetic webhook processing has been tested. Live Razorpay dashboard webhook delivery has not been verified.



\## 10. Parking Demand Analysis



The demand-analysis module includes:



\- ParkingDemandServlet

\- ParkingDemandService

\- ParkingDemandDAO



The current demand-analysis functionality uses historical weekday and hourly averages. It should not be described as a trained machine-learning prediction model.



\## 11. Listener Package



The `listener` package was inspected and contained no Java files at the time of documentation.



\## 12. API Documentation Scope



This document provides a backend class and module inventory.



It does not publish unverified HTTP endpoint URLs, request parameters, response formats or HTTP methods. Those details require inspection of the actual Servlet mappings and implementation.



\## 13. Backend Inventory Summary



| Package | Verified class count |

|---|---:|

| controller | 35 |

| service | 17 |

| dao | 23 |

| filter | 4 |

| listener | 0 |

| \*\*Total\*\* | \*\*79\*\* |



\## 14. Source Code Privacy



The complete Java implementation is maintained in a separate private project repository.



This public portfolio document exposes only architectural information and class names, not private source code, database credentials, payment secrets or internal implementation details.



\---



\*\*Project:\*\* SmartParkingAI  

\*\*Developer:\*\* Neeraj Chauhan  

\*\*Backend:\*\* Java Servlets, Service Layer, JDBC/DAO and MySQL



Copyright (c) 2026 Neeraj Chauhan. All Rights Reserved.

