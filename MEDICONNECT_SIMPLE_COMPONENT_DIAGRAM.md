# 🏥 MEDICONNECT - Simplified Component Diagram

## Complete System Components (Simple View)

```
┌─────────────────────────────────────────────────────────────────────────┐
│                     MEDICONNECT SYSTEM ARCHITECTURE                      │
└─────────────────────────────────────────────────────────────────────────┘


        ┌──────────────────┐
        │   <<component>>  │◄─────── Mobile/Web Users
        │  Flutter Web App │
        │   (Client Side)  │
        └──────────────────┘
                 │
                 │ HTTP REST API Calls
                 │ (JSON, JWT Auth)
                 │
                 ▼
        ┌──────────────────┐
        │   <<component>>  │
        │   API Gateway    │◄─────── Port: 8000
        │  (Django REST)   │
        └──────────────────┘
                 │
                 │ Business Logic
                 │ & Validation
                 ▼
        ┌──────────────────┐
        │   <<component>>  │
        │   Django ORM     │
        │  (Data Access)   │
        └──────────────────┘
                 │
                 │ SQL Queries
                 │
                 ▼
        ┌──────────────────┐
        │   <<component>>  │
        │  SQLite Database │
        │  (Data Storage)  │
        └──────────────────┘
```

---

## Detailed Component Breakdown

### **Component 1: Flutter Web Application (Frontend)**

```
┌────────────────────────────────────────────────────────────────┐
│                    <<component>>                               │
│                 Flutter Web Application                        │
├────────────────────────────────────────────────────────────────┤
│  Sub-components:                                               │
│  • Authentication Module (Login, Signup)                       │
│  • Patient Dashboard                                           │
│  • Doctor Dashboard                                            │
│  • Appointment Management                                      │
│  • Medical Records Viewer                                      │
│  • Chat Interface                                              │
│  • Pharmacy & Equipment Orders                                 │
│  • Profile Management                                          │
├────────────────────────────────────────────────────────────────┤
│  Provided Interfaces:                                          │
│  • User Interface (UI/UX)                                      │
│  • State Management (Provider)                                 │
│                                                                 │
│  Required Interfaces:                                          │
│  • HTTP Client → API Gateway                                   │
│  • Secure Storage → Token Management                           │
└────────────────────────────────────────────────────────────────┘
         │
         │ Sends: POST /api/auth/login/ {username, password}
         │ Sends: GET /api/appointments/
         │ Sends: POST /api/chat/messages/
         │ Receives: JSON responses {data, status}
         ▼
```

### **Component 2: API Gateway (Django REST Framework)**

```
┌────────────────────────────────────────────────────────────────┐
│                    <<component>>                               │
│                    API Gateway (Django)                        │
│                      Port: 8000                                │
├────────────────────────────────────────────────────────────────┤
│  Sub-components:                                               │
│  • Authentication API                                          │
│  • Profile API (Patient/Doctor)                               │
│  • Appointment API                                             │
│  • Medical Records API                                         │
│  • Prescription API                                            │
│  • Chat API                                                    │
│  • Pharmacy Orders API                                         │
│  • Equipment Orders API                                        │
│  • Wearable Data API                                           │
│  • Notification API                                            │
├────────────────────────────────────────────────────────────────┤
│  Provided Interfaces:                                          │
│  • REST API Endpoints (10 APIs)                               │
│  • WebSocket Interface (Real-time chat)                       │
│  • JWT Authentication                                          │
│                                                                 │
│  Required Interfaces:                                          │
│  • Database Access → Django ORM                                │
└────────────────────────────────────────────────────────────────┘
         │
         │ ORM Queries: User.objects.filter(...)
         │ ORM Queries: Appointment.objects.create(...)
         │ Returns: QuerySet objects
         ▼
```

### **Component 3: Django ORM (Data Access Layer)**

```
┌────────────────────────────────────────────────────────────────┐
│                    <<component>>                               │
│                    Django ORM Layer                            │
├────────────────────────────────────────────────────────────────┤
│  Responsibilities:                                             │
│  • Object-Relational Mapping                                   │
│  • Query Building & Optimization                               │
│  • Transaction Management                                      │
│  • Model Validation                                            │
├────────────────────────────────────────────────────────────────┤
│  Provided Interfaces:                                          │
│  • Model Managers (User.objects, Appointment.objects)         │
│  • Query API                                                   │
│                                                                 │
│  Required Interfaces:                                          │
│  • Database Connection → SQLite                                │
└────────────────────────────────────────────────────────────────┘
         │
         │ SQL: SELECT * FROM users WHERE...
         │ SQL: INSERT INTO appointments VALUES...
         │ SQL: UPDATE profiles SET...
         ▼
```

### **Component 4: SQLite Database (Storage Layer)**

```
┌────────────────────────────────────────────────────────────────┐
│                    <<component>>                               │
│                   SQLite Database                              │
│                    File: db.sqlite3                            │
├────────────────────────────────────────────────────────────────┤
│  Tables (11):                                                  │
│  • auth_user (Users)                                           │
│  • api_patientprofile                                          │
│  • api_doctorprofile                                           │
│  • api_appointment                                             │
│  • api_medicalrecord                                           │
│  • api_prescription                                            │
│  • api_chatmessage                                             │
│  • api_notification                                            │
│  • api_pharmacyorder                                           │
│  • api_equipmentorder                                          │
│  • api_wearabledata                                            │
├────────────────────────────────────────────────────────────────┤
│  Provided Interfaces:                                          │
│  • Data Persistence                                            │
│  • ACID Transactions                                           │
│  • Query Execution                                             │
└────────────────────────────────────────────────────────────────┘
```

---

## Component Interaction Flow Diagram

### **Flow 1: User Authentication**

```
┌─────────────┐
│   Flutter   │
│   Login     │
│    Page     │
└─────────────┘
       │
       │ POST /api/auth/login/
       │ Body: {username: "farhan", password: "password123"}
       ▼
┌─────────────┐
│  Auth API   │
│  (Django)   │
└─────────────┘
       │
       │ User.objects.get(username="farhan")
       ▼
┌─────────────┐
│  Django ORM │
└─────────────┘
       │
       │ SELECT * FROM auth_user WHERE username="farhan"
       ▼
┌─────────────┐
│   SQLite    │
│  Database   │
└─────────────┘
       │
       │ User data returned
       ▼
┌─────────────┐
│  Django ORM │
└─────────────┘
       │
       │ Generate JWT Token
       ▼
┌─────────────┐
│  Auth API   │
└─────────────┘
       │
       │ Response: {access_token, refresh_token, user_data}
       ▼
┌─────────────┐
│   Flutter   │
│  Dashboard  │
└─────────────┘
```

### **Flow 2: Book Appointment**

```
┌─────────────┐
│  Patient    │
│  Flutter    │
│  Booking    │
└─────────────┘
       │
       │ POST /api/appointments/
       │ Body: {doctor_id: 5, date: "2025-11-01", symptoms: "..."}
       ▼
┌─────────────┐
│ Appointment │
│    API      │
└─────────────┘
       │
       │ Appointment.objects.create(...)
       ▼
┌─────────────┐
│  Django ORM │
└─────────────┘
       │
       │ INSERT INTO api_appointment VALUES (...)
       ▼
┌─────────────┐
│   SQLite    │
│  Database   │
└─────────────┘
       │
       │ Appointment created
       ▼
┌─────────────┐
│Notification │
│   System    │
└─────────────┘
       │
       │ Notification.objects.create(user_id=doctor_id, ...)
       ▼
┌─────────────┐
│   SQLite    │
│  Database   │
└─────────────┘
       │
       │ Success response
       ▼
┌─────────────┐
│   Flutter   │
│ Confirmation│
└─────────────┘
```

---

## Complete System Component Diagram (UML Style)

```
                    ┌────────────────────────┐
                    │    <<component>>       │
                    │   Authentication       │
                    │   Module (Flutter)     │
                    └────────────────────────┘
                              │
                              │ User credentials
                              ▼
        ┌────────────────────────────────────────┐
        │         <<component>>                  │
        │      Patient Module (Flutter)          │
        │  • Dashboard                           │
        │  • Doctor Search                       │
        │  • Appointments                        │
        │  • Medical Records                     │─┐
        │  • Chat                                │ │
        │  • Pharmacy Orders                     │ │
        └────────────────────────────────────────┘ │
                              │                     │
                              │                     │ Patient data
        ┌────────────────────────────────────────┐ │
        │         <<component>>                  │ │
        │      Doctor Module (Flutter)           │ │
        │  • Dashboard                           │ │
        │  • Appointment Requests                │ │
        │  • Patient Records                     │◄┘
        │  • Prescriptions                       │
        │  • Notifications                       │
        └────────────────────────────────────────┘
                              │
                              │ HTTP REST API
                              │ (JSON, Port 8000)
                              ▼
        ┌────────────────────────────────────────┐
        │         <<component>>                  │
        │       Services Layer                   │
        │  • API Service                         │
        │  • Auth Service (JWT)                  │
        │  • Profile Service                     │
        └────────────────────────────────────────┘
                              │
                              │ API Calls
                              ▼
        ┌────────────────────────────────────────┐
        │         <<component>>                  │
        │     Django REST Framework              │
        │     (API Gateway - Port 8000)          │
        │                                         │
        │  Endpoints:                            │
        │  • /api/auth/*                         │
        │  • /api/profiles/*                     │
        │  • /api/appointments/*                 │
        │  • /api/medical-records/*              │
        │  • /api/prescriptions/*                │
        │  • /api/chat/*                         │
        │  • /api/pharmacy/*                     │
        │  • /api/equipment/*                    │
        │  • /api/wearable/*                     │
        │  • /api/notifications/*                │
        └────────────────────────────────────────┘
                              │
                              │ Business logic & validation
                              ▼
        ┌────────────────────────────────────────┐
        │         <<component>>                  │
        │      Business Logic Layer              │
        │  • Authentication (JWT)                │
        │  • Authorization (Permissions)         │
        │  • Validation (Serializers)            │
        │  • Notification Triggers               │
        └────────────────────────────────────────┘
                              │
                              │ ORM queries
                              ▼
        ┌────────────────────────────────────────┐
        │         <<component>>                  │
        │         Django ORM                     │
        │     (Data Access Layer)                │
        │                                         │
        │  Models:                               │
        │  • User                                │
        │  • PatientProfile                      │
        │  • DoctorProfile                       │
        │  • Appointment                         │
        │  • MedicalRecord                       │
        │  • Prescription                        │
        │  • ChatMessage                         │
        │  • Notification                        │
        │  • PharmacyOrder                       │
        │  • EquipmentOrder                      │
        │  • WearableData                        │
        └────────────────────────────────────────┘
                              │
                              │ SQL queries
                              ▼
        ┌────────────────────────────────────────┐
        │         <<component>>                  │
        │       SQLite Database                  │
        │        (db.sqlite3)                    │
        │                                         │
        │  Storage: All tables (11)              │
        │  ACID transactions                     │
        └────────────────────────────────────────┘
```

---

## Ports & Interfaces Summary

### **Ports:**
- **Frontend Port:** Dynamic (Flutter Dev Server, typically 50000-60000)
- **Backend Port:** 8000 (Django Development Server)
- **Database:** File-based (no network port)

### **Interfaces:**

| Component | Provides | Requires |
|-----------|----------|----------|
| **Flutter App** | UI/UX, User interactions | HTTP Client, Secure Storage |
| **Services Layer** | API calls, State management | Backend REST API |
| **Django API** | REST endpoints, WebSocket | Database access via ORM |
| **Business Logic** | Validation, Auth, Notifications | Model access |
| **Django ORM** | Object-relational mapping | Database connection |
| **SQLite DB** | Data persistence | None |

### **Data Flow:**

```
User Input (Frontend)
    ↓ JSON Request
API Service (Flutter)
    ↓ HTTP POST/GET/PATCH
Django REST API (Backend)
    ↓ Python Objects
Business Logic Layer
    ↓ ORM Calls
Django ORM
    ↓ SQL Queries
SQLite Database
    ↓ Data Response
(Reverse flow back to user)
```

---

## Key Routes & Data Exchange

### **Authentication Routes:**
```
POST /api/auth/register/
  → Input: User data + Profile data
  → Output: {user, profile, tokens}

POST /api/auth/login/
  → Input: {username, password}
  → Output: {access_token, refresh_token, user, profile}

GET /api/auth/me/
  → Header: Authorization: Bearer {token}
  → Output: {user, profile}
```

### **Appointment Routes:**
```
GET /api/appointments/
  → Output: List of appointments

POST /api/appointments/
  → Input: {doctor_id, date, time, symptoms}
  → Output: Created appointment
  → Trigger: Notification to doctor

PATCH /api/appointments/{id}/confirm/
  → Output: Updated appointment
  → Trigger: Notification to patient
```

### **Data Models Exchange:**
```
Frontend (Dart objects)
    ↓ Serialization to JSON
Backend (Python dictionaries)
    ↓ Django Serializers
Backend (Python Model objects)
    ↓ ORM Translation
Database (SQL rows)
```

---

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | Flutter (Dart) | Cross-platform UI |
| **State Management** | Provider | App state |
| **HTTP Client** | http package | API calls |
| **Storage** | flutter_secure_storage | Token storage |
| **Backend Framework** | Django 5.0.1 | Web framework |
| **API** | Django REST Framework | RESTful APIs |
| **Authentication** | JWT (Simple JWT) | Token-based auth |
| **ORM** | Django ORM | Database abstraction |
| **Database** | SQLite | Data persistence |

---

## Simple Visual Summary

```
┌───────────────┐
│   FRONTEND    │  Flutter Web App (UI)
│  (Port: Auto) │  
└───────────────┘
        ↕ HTTP REST (JSON)
┌───────────────┐
│   BACKEND     │  Django REST API
│  (Port: 8000) │
└───────────────┘
        ↕ ORM (Python Objects)
┌───────────────┐
│   DATABASE    │  SQLite (db.sqlite3)
│  (File-based) │
└───────────────┘
```

**3-Tier Architecture:**
1. **Presentation Tier:** Flutter (Client-side)
2. **Application Tier:** Django REST API (Server-side)
3. **Data Tier:** SQLite Database (Persistence)

---

**Yeh simplified component diagram hai jo aapke sample diagram ki tarah hai! 🎯**

**Main Components:**
- Flutter Web Application (Frontend)
- API Gateway (Django REST)
- Django ORM (Data Access)
- SQLite Database (Storage)

**All components clearly show their interfaces, ports, and data flow!** ✨


