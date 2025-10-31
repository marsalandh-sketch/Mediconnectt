# Quick Start - Run Your Integrated App in 5 Minutes! 🚀

## Step-by-Step Setup

### 1️⃣ Start Backend (Terminal 1)

```bash
# Navigate to backend
cd "c:\fyp project new milestone\mediconnect_backend"

# If first time, run setup
.\setup.bat

# If already setup, just start server
python manage.py runserver
```

**Backend will run at:** `http://localhost:8000`

### 2️⃣ Install Flutter Packages (Terminal 2)

```bash
# Navigate to Flutter project
cd "C:\Users\sehar\AndroidStudioProjects\Mediconnectt"

# Install new packages
flutter pub get
```

### 3️⃣ Configure IP Address

Open: `lib\services\api_service.dart`

Find line 9 and update based on your device:

```dart
// For Android Emulator (default - already set):
static const String baseUrl = 'http://10.0.2.2:8000/api';

// For Physical Android Device (replace with YOUR computer's IP):
// static const String baseUrl = 'http://192.168.1.5:8000/api';

// For iOS Simulator:
// static const String baseUrl = 'http://localhost:8000/api';
```

**To find your IP:**
- Open CMD (Windows)
- Type: `ipconfig`
- Look for "IPv4 Address" (e.g., 192.168.1.5)

### 4️⃣ Run Flutter App

```bash
# Make sure you're in Flutter project directory
cd "C:\Users\sehar\AndroidStudioProjects\Mediconnectt"

# Run app
flutter run
```

---

## ✅ Test Your Integration

### Test 1: Register a New Patient

1. Click "Don't have an account? Sign Up"
2. Select "Patient"
3. Fill the form:
   - Full Name: `Test Patient`
   - Email: `test@example.com`
   - Password: `test123`
   - Confirm Password: `test123`
   - Phone: `+923001234567`
4. Check "I agree to terms"
5. Click "Create Account"
6. ✅ Should auto-login to dashboard!

### Test 2: Login

1. Go to Login page
2. Enter:
   - Username: `test` (email prefix before @)
   - Password: `test123`
3. Click Login
4. ✅ Should redirect to Patient Dashboard

### Test 3: Check Backend

1. Open browser: `http://localhost:8000/admin`
2. Login with your superuser account
3. Go to "Users" section
4. ✅ You should see your registered "Test Patient" user!

---

## 🎯 What's Working Now?

✅ **Authentication**
- Patient registration
- Login with username/password
- JWT token storage
- Auto token refresh

✅ **Backend Ready**
- 50+ API endpoints
- MongoDB database
- Admin panel
- Real-time WebSocket support

✅ **Frontend Updated**
- Login page → Backend API
- Signup page → Backend API
- 8+ service files created
- Token management

---

## 🔄 What's Next?

The following pages still need backend integration (currently using dummy data):

📋 **Still Using Dummy Data:**
- Patient Dashboard (appointments, stats)
- Doctor Dashboard (appointments, patients)
- Appointment Pages (booking, history)
- Chat Pages (messages)
- Pharmacy/Equipment Pages (orders)

**Good News:** All service files are ready! Just need to call them in the UI pages.

---

## 🐛 Common Issues

### ❌ "Connection refused"
**Fix:** Make sure Django server is running (`python manage.py runserver`)

### ❌ "Login failed"
**Fix:** Check username (use email prefix, not full email)

### ❌ "User not found"
**Fix:** Register first, then login

### ❌ "Invalid IP"
**Fix:** Update IP in `api_service.dart` (see Step 3)

---

## 📱 Quick Test Commands

### Backend Test (Check if running):
```bash
curl http://localhost:8000/api/auth/login/ -X POST -H "Content-Type: application/json" -d "{\"username\":\"test\",\"password\":\"test123\"}"
```

### Create Admin User:
```bash
cd "c:\fyp project new milestone\mediconnect_backend"
python manage.py createsuperuser
```

---

## 🎉 Success Checklist

- [ ] Django server running (Terminal 1)
- [ ] Flutter app running (Terminal 2)
- [ ] Can register new patient
- [ ] Can login successfully
- [ ] User appears in Django admin
- [ ] No errors in console

---

## 📚 Full Documentation

For detailed information:
- **Complete Integration Guide:** `BACKEND_INTEGRATION_GUIDE.md`
- **Backend Docs:** `c:\fyp project new milestone\mediconnect_backend\README.md`
- **API Testing:** Backend folder → `API_TESTING_GUIDE.md`

---

## ⚡ One-Liner Quick Start

```bash
# Backend (Terminal 1)
cd "c:\fyp project new milestone\mediconnect_backend" && python manage.py runserver

# Flutter (Terminal 2)
cd "C:\Users\sehar\AndroidStudioProjects\Mediconnectt" && flutter pub get && flutter run
```

---

**You're ready to go! Happy coding! 🚀**

