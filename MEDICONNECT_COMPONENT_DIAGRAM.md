# 🏥 MEDICONNECT - Complete Component Diagram & Flow Overview

## 📱 System Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        MEDICONNECT SYSTEM                            │
│                                                                      │
│  ┌──────────────┐         ┌──────────────┐        ┌──────────────┐ │
│  │   FLUTTER    │◄────────►│    DJANGO    │◄───────►│   SQLite     │ │
│  │   FRONTEND   │  REST    │   BACKEND    │  ORM   │   DATABASE   │ │
│  │  (Mobile/Web)│   API    │    (API)     │        │              │ │
│  └──────────────┘         └──────────────┘        └──────────────┘ │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🎯 Complete System Components

### 1️⃣ **FRONTEND (Flutter)**

```
┌─────────────────────────────────────────────────────────────────┐
│                     FLUTTER APP STRUCTURE                        │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                   AUTHENTICATION                        │    │
│  │  • login_page.dart                                      │    │
│  │  • patient_signup_page.dart                            │    │
│  │  • doctor_signup_page.dart                             │    │
│  └────────────────────────────────────────────────────────┘    │
│                           ▼                                      │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                  ROLE SELECTION                         │    │
│  │  • role_selection_page.dart                            │    │
│  └────────────────────────────────────────────────────────┘    │
│                           ▼                                      │
│  ┌─────────────────────┬──────────────────────────────────┐    │
│  │   PATIENT SIDE      │      DOCTOR SIDE                  │    │
│  ├─────────────────────┼──────────────────────────────────┤    │
│  │ • patient_dashboard │ • doctor_dashboard.dart          │    │
│  │ • patient_profile   │ • doctor_profile_page.dart       │    │
│  │ • doctor_search     │ • appointments_screen.dart       │    │
│  │ • appointments      │ • patient_records_page.dart      │    │
│  │ • medical_records   │ • prescriptions_page.dart        │    │
│  │ • chat_screen       │ • chat_screen.dart               │    │
│  │ • pharmacy_page     │ • doctor_requests_page.dart      │    │
│  │ • equipment_page    │ • notifications_page.dart        │    │
│  │ • wearable_data     │                                   │    │
│  └─────────────────────┴──────────────────────────────────┘    │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                   SERVICES LAYER                        │    │
│  │  • api_service.dart         (HTTP Client)              │    │
│  │  • auth_service.dart        (JWT Auth)                 │    │
│  │  • profile_service.dart     (Profile State)            │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 2️⃣ **BACKEND (Django)**

```
┌─────────────────────────────────────────────────────────────────┐
│                      DJANGO BACKEND STRUCTURE                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │                    API ENDPOINTS                        │    │
│  │  (api/views.py)                                        │    │
│  ├────────────────────────────────────────────────────────┤    │
│  │  AUTH APIs:                                            │    │
│  │  • POST   /api/auth/register/                         │    │
│  │  • POST   /api/auth/login/                            │    │
│  │  • GET    /api/auth/me/                               │    │
│  │  • POST   /api/auth/logout/                           │    │
│  ├────────────────────────────────────────────────────────┤    │
│  │  PROFILE APIs:                                         │    │
│  │  • GET    /api/profiles/patient/                      │    │
│  │  • PATCH  /api/profiles/patient/{id}/                 │    │
│  │  • GET    /api/profiles/doctor/                       │    │
│  │  • PATCH  /api/profiles/doctor/{id}/                  │    │
│  ├────────────────────────────────────────────────────────┤    │
│  │  APPOINTMENT APIs:                                     │    │
│  │  • GET    /api/appointments/                          │    │
│  │  • POST   /api/appointments/                          │    │
│  │  • PATCH  /api/appointments/{id}/confirm/             │    │
│  │  • PATCH  /api/appointments/{id}/cancel/              │    │
│  ├────────────────────────────────────────────────────────┤    │
│  │  MEDICAL RECORD APIs:                                  │    │
│  │  • GET    /api/medical-records/                       │    │
│  │  • POST   /api/medical-records/                       │    │
│  ├────────────────────────────────────────────────────────┤    │
│  │  PRESCRIPTION APIs:                                    │    │
│  │  • GET    /api/prescriptions/                         │    │
│  │  • POST   /api/prescriptions/                         │    │
│  ├────────────────────────────────────────────────────────┤    │
│  │  CHAT APIs:                                            │    │
│  │  • GET    /api/chat/messages/                         │    │
│  │  • POST   /api/chat/messages/                         │    │
│  ├────────────────────────────────────────────────────────┤    │
│  │  PHARMACY APIs:                                        │    │
│  │  • GET    /api/pharmacy/orders/                       │    │
│  │  • POST   /api/pharmacy/orders/                       │    │
│  ├────────────────────────────────────────────────────────┤    │
│  │  EQUIPMENT APIs:                                       │    │
│  │  • GET    /api/equipment/orders/                      │    │
│  │  • POST   /api/equipment/orders/                      │    │
│  ├────────────────────────────────────────────────────────┤    │
│  │  WEARABLE DATA APIs:                                   │    │
│  │  • GET    /api/wearable/                              │    │
│  │  • POST   /api/wearable/                              │    │
│  ├────────────────────────────────────────────────────────┤    │
│  │  NOTIFICATION APIs:                                    │    │
│  │  • GET    /api/notifications/                         │    │
│  │  • PATCH  /api/notifications/{id}/read/               │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

### 3️⃣ **DATABASE MODELS**

```
┌─────────────────────────────────────────────────────────────────┐
│                      DATABASE SCHEMA (SQLite)                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  USER (Django Auth User)                               │    │
│  │  • id (PK)                                             │    │
│  │  • username                                            │    │
│  │  • email                                               │    │
│  │  • password (hashed)                                   │    │
│  │  • first_name, last_name                               │    │
│  │  • is_patient, is_doctor                               │    │
│  └────────────────────────────────────────────────────────┘    │
│                    ▼                    ▼                        │
│  ┌─────────────────────────┐  ┌────────────────────────┐       │
│  │  PATIENT PROFILE        │  │  DOCTOR PROFILE        │       │
│  │  • id (PK)              │  │  • id (PK)             │       │
│  │  • user (FK)            │  │  • user (FK)           │       │
│  │  • phone_number         │  │  • specialization      │       │
│  │  • date_of_birth        │  │  • license_number      │       │
│  │  • gender               │  │  • experience_years    │       │
│  │  • blood_group          │  │  • consultation_fee    │       │
│  │  • address              │  │  • phone_number        │       │
│  │  • allergies            │  │  • clinic_address      │       │
│  │  • chronic_conditions   │  │  • availability        │       │
│  │  • emergency contacts   │  │  • rating              │       │
│  │  • height, weight       │  │  • bio                 │       │
│  └─────────────────────────┘  └────────────────────────┘       │
│           │                              │                       │
│           └──────────┬───────────────────┘                       │
│                      ▼                                           │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  APPOINTMENT                                           │    │
│  │  • id (PK)                                             │    │
│  │  • patient (FK → PatientProfile)                      │    │
│  │  • doctor (FK → DoctorProfile)                        │    │
│  │  • appointment_date                                    │    │
│  │  • appointment_time                                    │    │
│  │  • status (pending/confirmed/cancelled/completed)      │    │
│  │  • symptoms                                            │    │
│  │  • notes                                               │    │
│  └────────────────────────────────────────────────────────┘    │
│                      ▼                                           │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  MEDICAL RECORD                                        │    │
│  │  • id (PK)                                             │    │
│  │  • patient (FK)                                        │    │
│  │  • doctor (FK)                                         │    │
│  │  • appointment (FK)                                    │    │
│  │  • diagnosis                                           │    │
│  │  • treatment                                           │    │
│  │  • notes                                               │    │
│  │  • created_at                                          │    │
│  └────────────────────────────────────────────────────────┘    │
│                      ▼                                           │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  PRESCRIPTION                                          │    │
│  │  • id (PK)                                             │    │
│  │  • medical_record (FK)                                 │    │
│  │  • patient (FK)                                        │    │
│  │  • doctor (FK)                                         │    │
│  │  • medications (JSON)                                  │    │
│  │  • instructions                                        │    │
│  │  • created_at                                          │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  CHAT MESSAGE                                          │    │
│  │  • id (PK)                                             │    │
│  │  • sender (FK → User)                                  │    │
│  │  • receiver (FK → User)                                │    │
│  │  • message                                             │    │
│  │  • timestamp                                           │    │
│  │  • is_read                                             │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  PHARMACY ORDER                                        │    │
│  │  • id (PK)                                             │    │
│  │  • patient (FK)                                        │    │
│  │  • prescription (FK)                                   │    │
│  │  • items (JSON)                                        │    │
│  │  • total_amount                                        │    │
│  │  • delivery_address                                    │    │
│  │  • status                                              │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  EQUIPMENT ORDER                                       │    │
│  │  • id (PK)                                             │    │
│  │  • patient (FK)                                        │    │
│  │  • equipment_name                                      │    │
│  │  • quantity                                            │    │
│  │  • rental_period                                       │    │
│  │  • total_amount                                        │    │
│  │  • status                                              │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  WEARABLE DATA                                         │    │
│  │  • id (PK)                                             │    │
│  │  • patient (FK)                                        │    │
│  │  • data_type (heart_rate/steps/sleep/etc)             │    │
│  │  • value                                               │    │
│  │  • timestamp                                           │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  NOTIFICATION                                          │    │
│  │  • id (PK)                                             │    │
│  │  • user (FK)                                           │    │
│  │  • title                                               │    │
│  │  • message                                             │    │
│  │  • notification_type                                   │    │
│  │  • is_read                                             │    │
│  │  • created_at                                          │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌────────────────────────────────────────────────────────┐    │
│  │  DOCTOR REVIEW                                         │    │
│  │  • id (PK)                                             │    │
│  │  • doctor (FK)                                         │    │
│  │  • patient (FK)                                        │    │
│  │  • rating (1-5)                                        │    │
│  │  • review_text                                         │    │
│  │  • created_at                                          │    │
│  └────────────────────────────────────────────────────────┘    │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 🔄 Complete User Flows

### **FLOW 1: Patient Registration & Login**

```
┌────────────┐     ┌──────────────┐     ┌─────────────┐
│  Patient   │────►│ Signup Page  │────►│   Backend   │
│   Opens    │     │  (Flutter)   │     │   Django    │
│    App     │     └──────────────┘     └─────────────┘
└────────────┘            │                      │
                          │  POST /api/auth/    │
                          │  register/          │
                          │─────────────────────►│
                          │                      │
                          │  Creates User +      │
                          │  PatientProfile      │
                          │                      │
                          │◄─────────────────────│
                          │  Returns JWT Token   │
                          │                      │
                          ▼                      │
                   ┌──────────────┐             │
                   │ Login Page   │             │
                   └──────────────┘             │
                          │                      │
                          │  POST /api/auth/    │
                          │  login/             │
                          │─────────────────────►│
                          │                      │
                          │  Validates & Returns │
                          │  JWT + User Data     │
                          │◄─────────────────────│
                          │                      │
                          ▼                      │
                   ┌──────────────┐             │
                   │  Dashboard   │             │
                   │ (Auto-filled │             │
                   │   Profile)   │             │
                   └──────────────┘             │
```

### **FLOW 2: Appointment Booking & Notifications**

```
┌─────────────┐     ┌──────────────┐     ┌──────────────┐
│   Patient   │────►│ Find Doctor  │────►│   Select     │
│  (Farhan)   │     │  Search Page │     │  Dr. Ayesha  │
└─────────────┘     └──────────────┘     └──────────────┘
                                                 │
                                                 ▼
                                          ┌──────────────┐
                                          │ Book         │
                                          │ Appointment  │
                                          └──────────────┘
                                                 │
                                                 │ POST /api/
                                                 │ appointments/
                                                 ▼
                                          ┌──────────────┐
                                          │   BACKEND    │
                                          │   Creates:   │
                                          │ • Appointment│
                                          │ • Notification│
                                          │   (to Doctor)│
                                          └──────────────┘
                                                 │
                    ┌────────────────────────────┴────────────┐
                    ▼                                         ▼
            ┌──────────────┐                          ┌─────────────┐
            │  Dr. Ayesha  │                          │   Patient   │
            │  Dashboard   │                          │   Farhan    │
            │              │                          │   Dashboard │
            │ Notification:│                          └─────────────┘
            │ "New Request"│                                 │
            └──────────────┘                                 │
                    │                                         │
                    │ Doctor Accepts/Cancels                 │
                    │ PATCH /api/appointments/{id}/confirm   │
                    │                                         │
                    ▼                                         │
            ┌──────────────┐                                 │
            │   BACKEND    │                                 │
            │   Updates:   │                                 │
            │ • Appointment│                                 │
            │   Status     │                                 │
            │ • Creates    │                                 │
            │   Notification                                 │
            │   (to Patient)                                 │
            └──────────────┘                                 │
                    │                                         │
                    └────────────────────────────────────────►│
                                                              │
                                                              ▼
                                                    ┌─────────────┐
                                                    │   Patient   │
                                                    │ Notification│
                                                    │ "Appointment│
                                                    │  Confirmed" │
                                                    └─────────────┘
```

### **FLOW 3: Medical Consultation Process**

```
┌─────────────┐                              ┌─────────────┐
│   Patient   │◄────────────────────────────►│   Doctor    │
│             │    1. Appointment Booking    │             │
└─────────────┘                              └─────────────┘
      │                                               │
      │  2. Confirmed Appointment                    │
      ▼                                               ▼
┌─────────────┐                              ┌─────────────┐
│  Patient    │◄────────────────────────────►│   Doctor    │
│  Arrives/   │    3. Consultation           │  Reviews    │
│  Connects   │       (Chat/Video)           │  History    │
└─────────────┘                              └─────────────┘
                                                     │
                                                     │
                                                     ▼
                                              ┌─────────────┐
                                              │   Doctor    │
                                              │  Creates:   │
                                              │ • Diagnosis │
                                              │ • Medical   │
                                              │   Record    │
                                              │ • Prescription
                                              └─────────────┘
                                                     │
                                                     │ POST /api/
                                                     │ medical-records/
                                                     │ prescriptions/
                                                     ▼
                                              ┌─────────────┐
                                              │   BACKEND   │
                                              │   Stores    │
                                              │   Data      │
                                              └─────────────┘
                                                     │
                                                     ▼
┌─────────────┐                              ┌─────────────┐
│   Patient   │◄────────────────────────────►│  Prescription│
│  Receives   │    4. Access Records         │   Available │
│  Notification                               │             │
└─────────────┘                              └─────────────┘
      │
      │ 5. Order Medicine
      ▼
┌─────────────┐
│  Pharmacy   │
│   Order     │
│   Placed    │
└─────────────┘
```

### **FLOW 4: Profile Auto-Population**

```
┌──────────────┐
│   Patient    │
│  Signs Up    │
│  (Enters:    │
│  - Name      │
│  - Email     │
│  - Phone     │
│  - DOB       │
│  - Address)  │
└──────────────┘
       │
       │ POST /api/auth/register/
       ▼
┌──────────────┐
│   BACKEND    │
│   Creates:   │
│  • User      │
│  • Profile   │
│  (with data) │
└──────────────┘
       │
       │ Returns JWT + User Data
       ▼
┌──────────────┐
│   Patient    │
│  Logs In     │
└──────────────┘
       │
       │ GET /api/auth/me/
       ▼
┌──────────────┐
│   BACKEND    │
│   Returns:   │
│  • User Info │
│  • Profile   │
│    Data      │
└──────────────┘
       │
       │ JSON Response
       ▼
┌──────────────┐
│  Dashboard   │
│  Shows:      │
│  - Name ✓    │
│  - Email ✓   │
│  - Phone ✓   │
│  - All Data ✓│
│  (Auto-filled│
│   from DB)   │
└──────────────┘
```

---

## 🔐 Authentication Flow

```
┌─────────────────────────────────────────────────────────────┐
│                   JWT AUTHENTICATION                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. User Login                                              │
│     ┌──────┐                                                │
│     │ User │ ─── POST /api/auth/login/ ───►                │
│     └──────┘     { username, password }                     │
│                                                              │
│  2. Backend Validates                                       │
│     ┌─────────┐                                             │
│     │ Backend │ ─── Checks credentials                      │
│     └─────────┘     ─── Generates JWT Token                │
│                                                              │
│  3. Token Returned                                          │
│     ┌──────┐                                                │
│     │ User │ ◄─── { access, refresh, user_data } ───       │
│     └──────┘                                                │
│                                                              │
│  4. Stored in SecureStorage                                 │
│     ┌─────────────┐                                         │
│     │ AuthService │ ─── Stores tokens locally              │
│     └─────────────┘                                         │
│                                                              │
│  5. All API Requests Include Token                         │
│     ┌──────┐                                                │
│     │ User │ ─── Headers: { Authorization: Bearer <token> } │
│     └──────┘                                                │
│                                                              │
│  6. Backend Validates Token                                 │
│     ┌─────────┐                                             │
│     │ Backend │ ─── Verifies JWT                            │
│     └─────────┘     ─── Returns user-specific data         │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 Data Flow Summary

```
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│             │         │             │         │             │
│   FLUTTER   │◄───────►│   DJANGO    │◄───────►│   SQLite    │
│   FRONTEND  │  HTTP   │   BACKEND   │   ORM   │  DATABASE   │
│             │  REST   │             │         │             │
│             │   API   │             │         │             │
└─────────────┘         └─────────────┘         └─────────────┘
      │                       │                       │
      │                       │                       │
      ▼                       ▼                       ▼
┌─────────────┐         ┌─────────────┐         ┌─────────────┐
│ UI/UX       │         │ Business    │         │ Data        │
│ Components  │         │ Logic       │         │ Storage     │
│             │         │ Validation  │         │ Persistence │
│ State Mgmt  │         │ Auth/Perms  │         │             │
└─────────────┘         └─────────────┘         └─────────────┘
```

---

## 🎭 User Roles & Permissions

```
┌───────────────────────────────────────────────────────────┐
│                    USER ROLES                              │
├───────────────────────────────────────────────────────────┤
│                                                            │
│  ┌──────────────────┐              ┌──────────────────┐  │
│  │     PATIENT      │              │      DOCTOR      │  │
│  ├──────────────────┤              ├──────────────────┤  │
│  │ Can:             │              │ Can:             │  │
│  │ • View Profile   │              │ • View Profile   │  │
│  │ • Edit Profile   │              │ • Edit Profile   │  │
│  │ • Search Doctors │              │ • View Requests  │  │
│  │ • Book Appt      │              │ • Accept/Decline │  │
│  │ • View Records   │              │ • View Patients  │  │
│  │ • Chat          │              │ • Create Records │  │
│  │ • Order Pharmacy │              │ • Prescribe     │  │
│  │ • Order Equip   │              │ • Chat          │  │
│  │ • Track Health  │              │ • View Reviews  │  │
│  │ • Rate Doctors  │              │                  │  │
│  └──────────────────┘              └──────────────────┘  │
│                                                            │
└───────────────────────────────────────────────────────────┘
```

---

## 🗂️ Current Database Population

### **Users & Profiles:**
- **Patients:** Sehar, Ayesha, Farhan
- **Doctors:** Dr. Ayesha Rahman, Dr. Sarah Ahmed, Dr. Ali Khan, Dr. Fatima Noor, Dr. Hassan Malik, Dr. Zainab Raza, Dr. Usman Tariq, Dr. Hira Siddiqui

### **Appointments:**
- Farhan → Dr. Ayesha Rahman (Pending)
- Multiple sample appointments across different doctors

### **Medical Records:**
- Complete records for all appointments
- Diagnosis, treatments, prescriptions

### **Notifications:**
- Doctor appointment requests
- Patient confirmations
- System notifications

### **Other Data:**
- Chat messages
- Pharmacy orders
- Equipment orders
- Wearable health data
- Doctor reviews

---

## 🚀 Current Status

✅ **Completed:**
- Backend API with all endpoints
- Frontend authentication & signup
- Patient dashboard with auto-population
- Database populated with dummy data
- Appointment booking system
- Notification system
- Medical records & prescriptions
- Chat, pharmacy, equipment modules

⏳ **Pending:**
- Doctor dashboard real-time data integration
- WebSocket for real-time chat
- Complete notification UI updates
- Doctor profile edit page backend integration

---

## 📱 Access Information

### **Backend:**
- URL: `http://localhost:8000`
- Admin: `http://localhost:8000/admin`

### **Frontend:**
- Chrome Web: `http://localhost:PORT` (auto-assigned)

### **Test Credentials:**

**Doctor:**
```
Username: ayesha_rahman
Password: password123
```

**Patient:**
```
Username: farhan
Password: password123
```

---

**Yeh complete overview hai apke MEDICONNECT project ka! 🎉**

All components are interconnected through REST APIs, with proper authentication and role-based access control.

