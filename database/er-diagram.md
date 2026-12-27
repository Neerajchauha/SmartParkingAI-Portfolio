\# SmartParkingAI – Entity Relationship Diagram



\## 1. Database Overview



\*\*Database:\*\* smart\_parking  

\*\*Total Tables:\*\* 18  

\*\*Verified Foreign Key Constraints:\*\* 18



The database supports user management, parking operations, bookings, payment records, AI conversations, marketplace administration and graph-based navigation.



\## 2. ER Diagram



The following diagram represents relationships confirmed through MySQL INFORMATION\_SCHEMA foreign-key metadata.



```mermaid

erDiagram

&#x20;   users ||--o{ ai\_conversations : owns

&#x20;   ai\_conversations ||--o{ ai\_messages : contains



&#x20;   users ||--o{ bookings : creates

&#x20;   parking\_slots ||--o{ bookings : reserved\_in



&#x20;   users ||--o{ marketplace\_admin\_audit : performs

&#x20;   parking\_locations ||--o{ marketplace\_admin\_audit : references

&#x20;   parking\_operators ||--o{ marketplace\_admin\_audit : references



&#x20;   parking\_floors ||--o{ parking\_entrances : contains

&#x20;   parking\_operators ||--o{ parking\_locations : manages

&#x20;   users ||--o| parking\_operators : associated\_with

&#x20;   parking\_operators ||--o| parking\_owner\_applications : has



&#x20;   parking\_path\_nodes ||--o{ parking\_path\_edges : source\_node

&#x20;   parking\_path\_nodes ||--o{ parking\_path\_edges : destination\_node



&#x20;   parking\_entrances o|--o| parking\_path\_nodes : linked\_to

&#x20;   parking\_floors ||--o{ parking\_path\_nodes : contains



&#x20;   parking\_slots ||--o| parking\_slot\_coordinates : positioned\_at

&#x20;   parking\_path\_nodes ||--o{ parking\_slot\_path\_connections : connects

&#x20;   parking\_slots ||--o{ parking\_slot\_path\_connections : mapped\_to

```



\## 3. Main Entity Groups



\### User Management

\- users

\- parking\_operators

\- parking\_owner\_applications



\### Parking Management

\- parking\_locations

\- parking\_floors

\- parking\_entrances

\- parking\_slots

\- parking\_pricing



\### Booking and Payments

\- bookings

\- payments

\- razorpay\_webhook\_events



\### AI Management

\- ai\_conversations

\- ai\_messages



\### Navigation

\- parking\_path\_nodes

\- parking\_path\_edges

\- parking\_slot\_coordinates

\- parking\_slot\_path\_connections



\### Administration

\- marketplace\_admin\_audit



\## 4. Verified Relationship Details



| Foreign Key | Parent | Child |

|---|---|---|

| fk\_ai\_conversation\_user | users.id | ai\_conversations.user\_id |

| fk\_ai\_message\_conversation | ai\_conversations.id | ai\_messages.conversation\_id |

| fk\_booking\_slot | parking\_slots.id | bookings.parking\_slot\_id |

| fk\_booking\_user | users.id | bookings.user\_id |

| fk\_market\_audit\_admin | users.id | marketplace\_admin\_audit.admin\_user\_id |

| fk\_market\_audit\_location | parking\_locations.location\_id | marketplace\_admin\_audit.location\_id |

| fk\_market\_audit\_operator | parking\_operators.operator\_id | marketplace\_admin\_audit.operator\_id |

| fk\_entrance\_floor | parking\_floors.floor\_id | parking\_entrances.floor\_id |

| fk\_location\_operator | parking\_operators.operator\_id | parking\_locations.operator\_id |

| fk\_operator\_user | users.id | parking\_operators.user\_id |

| fk\_owner\_application\_operator | parking\_operators.operator\_id | parking\_owner\_applications.operator\_id |

| fk\_edge\_from\_node | parking\_path\_nodes.node\_id | parking\_path\_edges.from\_node\_id |

| fk\_edge\_to\_node | parking\_path\_nodes.node\_id | parking\_path\_edges.to\_node\_id |

| fk\_node\_entrance | parking\_entrances.entrance\_id | parking\_path\_nodes.entrance\_id |

| fk\_node\_floor | parking\_floors.floor\_id | parking\_path\_nodes.floor\_id |

| fk\_slot\_coordinate | parking\_slots.id | parking\_slot\_coordinates.parking\_slot\_id |

| fk\_slot\_connection\_node | parking\_path\_nodes.node\_id | parking\_slot\_path\_connections.node\_id |

| fk\_slot\_connection\_slot | parking\_slots.id | parking\_slot\_path\_connections.parking\_slot\_id |



\## 5. Important Database Notes



\- The diagram shows verified foreign-key constraints.

\- `parking\_pricing` is present in the database but no foreign key was identified in the supplied metadata.

\- `payments` contains booking and user reference columns, but corresponding foreign-key constraints were not identified.

\- `razorpay\_webhook\_events` contains payment gateway event information; no foreign key was identified in the supplied metadata.

\- Nullable foreign-key columns allow optional relationships.

\- This diagram does not claim that every logical relationship is enforced by a database constraint.



\## 6. Database Integrity



Primary keys uniquely identify records. Foreign keys connect related entities and support referential integrity where configured.



Unique constraints additionally support one-to-one relationships for selected entities, including operator-user, owner-application-operator and slot-coordinate associations.



\---



\*\*Project:\*\* SmartParkingAI  

\*\*Database:\*\* MySQL – smart\_parking  

\*\*Developer:\*\* Neeraj Chauhan



Copyright (c) 2026 Neeraj Chauhan. All Rights Reserved.

