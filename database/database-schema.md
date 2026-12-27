\# SmartParkingAI – Database Schema Documentation



\## 1. Database Overview



\*\*Project:\*\* SmartParkingAI  

\*\*Database:\*\* smart\_parking  

\*\*Database Engine:\*\* MySQL  

\*\*Total Tables:\*\* 18  

\*\*Verified Foreign Key Constraints:\*\* 18



The SmartParkingAI database supports customer management, parking-owner operations, parking facilities, parking floors, parking slots, bookings, payment processing, AI conversations, graph-based navigation and administrative auditing.



This document is based on the supplied MySQL INFORMATION\_SCHEMA metadata.



\## 2. Database Tables



| No. | Table Name | Module |

|---:|---|---|

| 1 | users | User Management |

| 2 | ai\_conversations | AI Management |

| 3 | ai\_messages | AI Management |

| 4 | bookings | Booking Management |

| 5 | marketplace\_admin\_audit | Administration |

| 6 | parking\_entrances | Parking Navigation |

| 7 | parking\_floors | Parking Management |

| 8 | parking\_locations | Facility Management |

| 9 | parking\_operators | Operator Management |

| 10 | parking\_owner\_applications | Owner Applications |

| 11 | parking\_path\_edges | Navigation |

| 12 | parking\_path\_nodes | Navigation |

| 13 | parking\_pricing | Pricing |

| 14 | parking\_slot\_coordinates | Slot Navigation |

| 15 | parking\_slot\_path\_connections | Slot Navigation |

| 16 | parking\_slots | Parking Management |

| 17 | payments | Payment Management |

| 18 | razorpay\_webhook\_events | Payment Webhooks |



\## 3. Table-wise Column Definitions



\### 3.1 users



Purpose: Stores application user information and role details.



| Column | Data Type | Null | Key |

|---|---|---|---|

| id | int | NO | PK |

| name | varchar(100) | NO | |

| email | varchar(100) | NO | UNI |

| password | varchar(255) | NO | |

| phone | varchar(15) | YES | |

| role | varchar(20) | YES | |

| status | varchar(20) | NO | |



Note: The supplied metadata ends at the `status` column for this table. No additional columns are documented here.



\### 3.2 ai\_conversations



Purpose: Stores AI conversation records associated with users.



| Column | Data Type | Null | Key |

|---|---|---|---|

| id | bigint | NO | PK |

| user\_id | int | NO | FK |

| title | varchar(255) | NO | |

| created\_at | timestamp | YES | |

| updated\_at | timestamp | YES | |



\### 3.3 ai\_messages



Purpose: Stores individual messages belonging to AI conversations.



| Column | Data Type | Null | Key |

|---|---|---|---|

| id | bigint | NO | PK |

| conversation\_id | bigint | NO | FK |

| role | enum('user','assistant') | NO | |

| message | text | NO | |

| created\_at | timestamp | YES | |



\### 3.4 bookings



Purpose: Stores parking reservation and session-related booking information.



| Column | Data Type | Null | Key |

|---|---|---|---|

| booking\_id | bigint | NO | PK |

| user\_id | int | NO | FK |

| parking\_slot\_id | int | NO | FK |

| booking\_time | timestamp | NO | MUL |

| entry\_time | datetime | YES | |

| exit\_time | datetime | YES | |

| status | enum('BOOKED','ACTIVE','COMPLETED','CANCELLED') | NO | |

| total\_amount | decimal(10,2) | NO | |

| hourly\_rate | decimal(10,2) | YES | |

| created\_at | timestamp | NO | |

| updated\_at | timestamp | NO | |



\### 3.5 marketplace\_admin\_audit



Purpose: Stores administrative audit actions associated with operators and parking locations.



| Column | Data Type | Null | Key |

|---|---|---|---|

| audit\_id | bigint | NO | PK |

| admin\_user\_id | int | NO | FK |

| operator\_id | bigint | YES | FK |

| location\_id | int | YES | FK |

| action | varchar(50) | NO | |

| note | varchar(500) | YES | |

| created\_at | timestamp | NO | |



\### 3.6 parking\_entrances



Purpose: Stores parking entrance, exit and ramp information.



| Column | Data Type | Null | Key |

|---|---|---|---|

| entrance\_id | int | NO | PK |

| floor\_id | int | NO | FK |

| entrance\_name | varchar(100) | NO | |

| entrance\_type | enum('MAIN\_ENTRY','MAIN\_EXIT','RAMP') | NO | |

| x\_coordinate | decimal(8,2) | NO | |

| y\_coordinate | decimal(8,2) | NO | |

| status | enum('ACTIVE','INACTIVE') | YES | |

| created\_at | timestamp | YES | |



\### 3.7 parking\_floors



Purpose: Stores parking floor information.



| Column | Data Type | Null | Key |

|---|---|---|---|

| floor\_id | int | NO | PK |

| location\_id | int | YES | |

| floor\_name | varchar(50) | NO | |

| floor\_number | int | NO | UNI |

| status | enum('ACTIVE','INACTIVE') | NO | |

| created\_at | timestamp | YES | |



Note: `location\_id` is present in the supplied metadata, but no corresponding foreign-key constraint was included in the supplied FK output.



\### 3.8 parking\_locations



Purpose: Stores parking facility information and geographic details.



| Column | Data Type | Null | Key |

|---|---|---|---|

| location\_id | int | NO | PK |

| location\_name | varchar(100) | NO | |

| address | varchar(255) | YES | |

| latitude | decimal(10,7) | NO | |

| longitude | decimal(10,7) | NO | |

| status | enum('ACTIVE','INACTIVE') | YES | |

| created\_at | timestamp | YES | |

| operator\_id | bigint | YES | FK |

| country\_code | char(2) | YES | |

| country\_name | varchar(100) | YES | |

| state | varchar(120) | YES | |

| city | varchar(120) | YES | |

| currency\_code | char(3) | YES | |

| time\_zone | varchar(80) | YES | |

| approval\_status | varchar(20) | NO | MUL |

| description | text | YES | |

| contact\_phone | varchar(30) | YES | |



\### 3.9 parking\_operators



Purpose: Stores parking operator and business information.



| Column | Data Type | Null | Key |

|---|---|---|---|

| operator\_id | bigint | NO | PK |

| user\_id | int | NO | UNI, FK |

| business\_name | varchar(160) | NO | |

| business\_type | varchar(40) | NO | |

| contact\_email | varchar(150) | NO | |

| contact\_phone | varchar(30) | NO | |

| country\_code | char(2) | NO | |

| verification\_status | varchar(20) | NO | MUL |

| rejection\_reason | varchar(500) | YES | |

| created\_at | timestamp | NO | |

| updated\_at | timestamp | NO | |



\### 3.10 parking\_owner\_applications



Purpose: Stores parking-owner application and submitted parking facility information.



| Column | Data Type | Null | Key |

|---|---|---|---|

| application\_id | bigint | NO | PK |

| operator\_id | bigint | NO | UNI, FK |

| alternate\_phone | varchar(30) | YES | |

| id\_proof\_type | varchar(50) | YES | |

| id\_proof\_number | varchar(100) | YES | |

| parking\_name | varchar(160) | NO | |

| parking\_type | varchar(50) | NO | |

| area\_size | decimal(12,2) | YES | |

| area\_unit | varchar(30) | YES | |

| total\_slots | int | YES | |

| two\_wheeler\_slots | int | YES | |

| two\_wheeler\_hourly | decimal(10,2) | YES | |

| two\_wheeler\_daily | decimal(10,2) | YES | |

| four\_wheeler\_slots | int | YES | |

| four\_wheeler\_hourly | decimal(10,2) | YES | |

| four\_wheeler\_daily | decimal(10,2) | YES | |

| monthly\_pass | varchar(10) | YES | |

| monthly\_pass\_price | decimal(10,2) | YES | |

| address | text | YES | |

| locality | varchar(150) | YES | |

| landmark | varchar(150) | YES | |

| city | varchar(120) | YES | |

| state | varchar(120) | YES | |

| pincode | varchar(20) | YES | |

| maps\_link | varchar(500) | YES | |

| latitude | decimal(10,7) | YES | |

| longitude | decimal(10,7) | YES | |

| opening\_time | time | YES | |

| closing\_time | time | YES | |

| open\_24x7 | varchar(10) | YES | |

| weekly\_off | varchar(20) | YES | |

| facilities | text | YES | |

| owner\_id\_attached | varchar(10) | YES | |

| ownership\_proof\_attached | varchar(10) | YES | |

| parking\_photos\_attached | varchar(10) | YES | |

| gate\_photo\_attached | varchar(10) | YES | |

| owner\_signature | varchar(150) | YES | |

| declaration\_date | date | YES | |

| declaration\_place | varchar(150) | YES | |

| declaration\_accepted | varchar(10) | YES | |

| application\_status | varchar(20) | NO | |

| created\_at | timestamp | NO | |



Security note: Sensitive identity-related column names are documented, but no actual identity values or application records are included.



\### 3.11 parking\_path\_edges



Purpose: Stores graph connections between navigation nodes.



| Column | Data Type | Null | Key |

|---|---|---|---|

| edge\_id | int | NO | PK |

| from\_node\_id | int | NO | FK |

| to\_node\_id | int | NO | FK |

| distance\_m | decimal(8,2) | NO | |

| status | enum('ACTIVE','INACTIVE') | YES | |

| created\_at | timestamp | YES | |



\### 3.12 parking\_path\_nodes



Purpose: Stores graph nodes used in parking navigation.



| Column | Data Type | Null | Key |

|---|---|---|---|

| node\_id | int | NO | PK |

| floor\_id | int | NO | FK |

| entrance\_id | int | YES | UNI, FK |

| node\_name | varchar(100) | NO | |

| node\_type | enum('ENTRANCE','LANE','INTERSECTION','RAMP') | NO | |

| x\_coordinate | decimal(8,2) | NO | |

| y\_coordinate | decimal(8,2) | NO | |

| status | enum('ACTIVE','INACTIVE') | YES | |

| created\_at | timestamp | YES | |



\### 3.13 parking\_pricing



Purpose: Stores parking pricing information.



| Column | Data Type | Null | Key |

|---|---|---|---|

| pricing\_id | int | NO | PK |

| hourly\_rate | decimal(10,2) | NO | |

| updated\_at | timestamp | YES | |



\### 3.14 parking\_slot\_coordinates



Purpose: Stores coordinate information for parking slots.



| Column | Data Type | Null | Key |

|---|---|---|---|

| coordinate\_id | int | NO | PK |

| parking\_slot\_id | int | NO | UNI, FK |

| x\_coordinate | decimal(8,2) | NO | |

| y\_coordinate | decimal(8,2) | NO | |

| created\_at | timestamp | YES | |



\### 3.15 parking\_slot\_path\_connections



Purpose: Maps parking slots to graph navigation nodes.



| Column | Data Type | Null | Key |

|---|---|---|---|

| connection\_id | int | NO | PK |

| parking\_slot\_id | int | NO | FK |

| node\_id | int | NO | FK |

| connection\_distance\_m | decimal(8,2) | NO | |

| status | enum('ACTIVE','INACTIVE') | NO | |

| created\_at | timestamp | YES | |



\### 3.16 parking\_slots



Purpose: Stores parking slot identifiers, availability status and physical configuration.



| Column | Data Type | Null | Key |

|---|---|---|---|

| id | int | NO | PK |

| slot\_number | varchar(20) | NO | UNI |

| status | varchar(20) | NO | |

| floor\_id | int | YES | FK |

| distance\_from\_entrance\_m | decimal(8,2) | YES | |

| parking\_type | enum('90\_DEGREE','PARALLEL') | NO | |



\### 3.17 payments



Purpose: Stores payment gateway transaction and payment status information.



| Column | Data Type | Null | Key |

|---|---|---|---|

| payment\_id | bigint | NO | PK |

| booking\_id | bigint | NO | MUL |

| user\_id | int | NO | MUL |

| gateway\_name | varchar(30) | NO | |

| gateway\_order\_id | varchar(100) | NO | UNI |

| gateway\_payment\_id | varchar(100) | YES | UNI |

| amount\_paise | bigint | NO | |

| currency | varchar(10) | NO | |

| payment\_status | enum('CREATED','PAID','FAILED','REFUNDED') | NO | |

| payment\_method | varchar(30) | YES | |

| created\_at | timestamp | YES | |

| updated\_at | timestamp | YES | |



Note: `booking\_id` and `user\_id` have indexes, but their foreign-key constraints were not present in the supplied foreign-key metadata.



\### 3.18 razorpay\_webhook\_events



Purpose: Stores Razorpay webhook event identifiers and processing status.



| Column | Data Type | Null | Key |

|---|---|---|---|

| webhook\_event\_id | bigint | NO | PK |

| razorpay\_event\_id | varchar(100) | NO | UNI |

| event\_type | varchar(100) | NO | |

| gateway\_order\_id | varchar(100) | YES | |

| gateway\_payment\_id | varchar(100) | YES | |

| processing\_status | enum('RECEIVED','PROCESSED','FAILED') | NO | |

| received\_at | timestamp | YES | |

| processed\_at | timestamp | YES | |

| error\_message | varchar(500) | YES | |



\## 4. Verified Foreign Key Relationships



The following relationships were obtained from MySQL INFORMATION\_SCHEMA.KEY\_COLUMN\_USAGE.



| Constraint | Child Column | Referenced Column |

|---|---|---|

| fk\_ai\_conversation\_user | ai\_conversations.user\_id | users.id |

| fk\_ai\_message\_conversation | ai\_messages.conversation\_id | ai\_conversations.id |

| fk\_booking\_slot | bookings.parking\_slot\_id | parking\_slots.id |

| fk\_booking\_user | bookings.user\_id | users.id |

| fk\_market\_audit\_admin | marketplace\_admin\_audit.admin\_user\_id | users.id |

| fk\_market\_audit\_location | marketplace\_admin\_audit.location\_id | parking\_locations.location\_id |

| fk\_market\_audit\_operator | marketplace\_admin\_audit.operator\_id | parking\_operators.operator\_id |

| fk\_entrance\_floor | parking\_entrances.floor\_id | parking\_floors.floor\_id |

| fk\_location\_operator | parking\_locations.operator\_id | parking\_operators.operator\_id |

| fk\_operator\_user | parking\_operators.user\_id | users.id |

| fk\_owner\_application\_operator | parking\_owner\_applications.operator\_id | parking\_operators.operator\_id |

| fk\_edge\_from\_node | parking\_path\_edges.from\_node\_id | parking\_path\_nodes.node\_id |

| fk\_edge\_to\_node | parking\_path\_edges.to\_node\_id | parking\_path\_nodes.node\_id |

| fk\_node\_entrance | parking\_path\_nodes.entrance\_id | parking\_entrances.entrance\_id |

| fk\_node\_floor | parking\_path\_nodes.floor\_id | parking\_floors.floor\_id |

| fk\_slot\_coordinate | parking\_slot\_coordinates.parking\_slot\_id | parking\_slots.id |

| fk\_slot\_connection\_node | parking\_slot\_path\_connections.node\_id | parking\_path\_nodes.node\_id |

| fk\_slot\_connection\_slot | parking\_slot\_path\_connections.parking\_slot\_id | parking\_slots.id |



\## 5. Key and Index Legend



| Symbol | Meaning |

|---|---|

| PK | Primary Key |

| FK | Foreign Key |

| UNI | Unique Index |

| MUL | Non-unique Index |

| NO | Column does not allow NULL |

| YES | Column allows NULL |



\## 6. Database Design Observations



\### Primary Keys



Each table has a primary key for record identification.



\### Unique Constraints



Unique indexes were identified for:

\- `users.email`

\- `parking\_operators.user\_id`

\- `parking\_owner\_applications.operator\_id`

\- `parking\_path\_nodes.entrance\_id`

\- `parking\_slot\_coordinates.parking\_slot\_id`

\- `parking\_slots.slot\_number`

\- `payments.gateway\_order\_id`

\- `payments.gateway\_payment\_id`

\- `razorpay\_webhook\_events.razorpay\_event\_id`

\- `parking\_floors.floor\_number`



\### Indexing



The supplied metadata also identifies non-unique indexes on selected columns, including booking time, booking references, facility approval status, operator verification status and navigation references.



\### Relationship Integrity



Foreign-key constraints enforce referential integrity for the 18 verified relationships.



Some logical reference columns do not have a corresponding foreign-key constraint in the supplied metadata. Examples include:

\- `parking\_floors.location\_id`

\- `payments.booking\_id`

\- `payments.user\_id`



These should not be represented as enforced foreign-key relationships without additional verification.



\## 7. Database Security and Privacy



The database includes user credentials, operator contact information and owner application fields.



The public portfolio contains schema metadata only.



Never publish:

\- Actual user passwords or password hashes.

\- Personal phone numbers or email records.

\- Identity proof numbers.

\- Owner signatures.

\- Payment credentials or gateway secrets.

\- Private database connection credentials.



\## 8. Conclusion



The SmartParkingAI database uses a relational MySQL design to support parking operations, booking workflows, payment records, AI conversation storage, operator management and graph-based navigation.



The schema documentation is based on the supplied INFORMATION\_SCHEMA column and key metadata. It describes the inspected database structure and does not claim that unverified relationships are enforced.



\---



\*\*Project:\*\* SmartParkingAI  

\*\*Database:\*\* smart\_parking  

\*\*Developer:\*\* Neeraj Chauhan



Copyright (c) 2026 Neeraj Chauhan. All Rights Reserved.

