\# SmartParkingAI – Security Documentation



\## 1. Overview



SmartParkingAI uses Java Servlet filters and HTTP session-based authentication to control access to selected application resources.



The application includes separate authentication and role-authorization filters for customer, administrator and parking-owner workflows.



This document describes the verified security implementation and identifies areas requiring additional validation.



\## 2. Authentication



The application uses an HTTP session attribute named `loggedInUser` to identify the logged-in user.



The `AuthenticationFilter`:



\- Retrieves the existing HTTP session.

\- Checks the `loggedInUser` session attribute.

\- Verifies that the session value is an instance of the application's User model.

\- Allows the request to continue when the user is authenticated.

\- Redirects unauthenticated requests to the login page.



The filter is mapped to selected customer JSP pages and Servlet endpoints.



\## 3. Role-Based Authorization



\### Administrator Authorization



The `AdminAuthorizationFilter`:



\- Checks the existing HTTP session.

\- Verifies the logged-in User object.

\- Checks whether the user's role is ADMIN.

\- Redirects unauthenticated users to the login page.

\- Returns HTTP 403 when the user does not have administrator permission.



\### Parking Owner Authorization



The `OperatorAuthorizationFilter`:



\- Checks the existing HTTP session.

\- Verifies the logged-in User object.

\- Checks whether the user's role is OWNER.

\- Redirects unauthenticated users to the login page.

\- Returns HTTP 403 when the user does not have parking-owner permission.



\## 4. Security Filter Inventory



| Filter | Security responsibility |

|---|---|

| AuthenticationFilter | Session-based authentication |

| AdminAuthorizationFilter | Administrator role authorization |

| OperatorAuthorizationFilter | Parking-owner role authorization |

| ApprovedFacilityFilter | Currently does not enforce facility approval |



\## 5. Facility Approval Validation



The current `ApprovedFacilityFilter` reads a `locationId` request parameter but does not perform approval or ownership validation itself.



Its implementation allows the request to continue through the filter chain.



The code comments indicate that marketplace booking validation is expected in `BookingServlet` or its DAO layer.



Therefore, facility approval and ownership enforcement must be verified in the booking implementation before being considered an enforced security control.



\## 6. Payment Security



SmartParkingAI integrates Razorpay payment functionality and webhook event handling.



Payment credential storage, environment-based secret configuration, signature verification and production webhook security require separate implementation-level verification.



Never publish:

\- Razorpay Key Secret

\- Webhook Secret

\- Database passwords

\- API tokens

\- Private configuration files containing credentials



\## 7. Security Considerations



The following areas should be reviewed as part of a complete security assessment:



\- Authentication coverage across all protected Servlets and JSP pages.

\- Authorization checks on every sensitive administrative operation.

\- Parking-owner facility ownership validation.

\- Facility approval validation during marketplace booking.

\- Session expiration and logout behavior.

\- Session fixation protection and session ID rotation after login.

\- CSRF protection for state-changing requests.

\- Input validation and SQL injection prevention.

\- Secure password hashing.

\- HTTPS enforcement in deployed environments.

\- Razorpay webhook signature verification.

\- Protection of database and external API credentials.



These are review considerations and should not be interpreted as confirmation that every control is already implemented.



\## 8. Source Code and Credential Privacy



The complete Java source code is maintained separately from the public portfolio repository.



Credentials, database passwords, payment secrets and private configuration files must not be committed to the public repository.



\## 9. Security Status



The inspected filter implementation confirms session-based authentication checks and role-based authorization for selected resources.



A complete application security audit has not been performed. Additional Servlet, DAO, payment and deployment configuration reviews are required before making broader security or production-readiness claims.



\---



\*\*Project:\*\* SmartParkingAI  

\*\*Developer:\*\* Neeraj Chauhan  

\*\*Backend:\*\* Java Servlets, JDBC and MySQL



Copyright (c) 2026 Neeraj Chauhan. All Rights Reserved.

