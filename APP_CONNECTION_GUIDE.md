# 🚀 Mediconnect - App Database Connection Guide

## ✅ **Current Status: CONNECTED!**

Aapka app ab **SQLite database** se connected hai aur backend se data fetch/save kar raha hai!

---

## 🖥️ **Running Servers:**

### **1. Backend Server** (Django + SQLite)
- **URL:** `http://localhost:8000`
- **Database:** SQLite (`db.sqlite3`)
- **Admin Panel:** `http://localhost:8000/admin`
- **API Root:** `http://localhost:8000/api/`
- **Status:** ✅ Running in background

### **2. Flutter App** (Frontend)
- **Platform:** Android/iOS
- **Backend URL:** `http://10.0.2.2:8000/api` (for Android Emulator)
- **Status:** ✅ Building and running

---

## 🧪 **How to Test Connection:**

### **Test 1: User Registration (Sign Up)**

**Steps:**
1. App khulega → "Get Started" button
2. "Sign Up" click karo
3. "I'm a Patient" select karo
4. Form bharo:
   ```
   Full Name: Test Patient
   Email: test@example.com
   Password: test123
   Confirm Password: test123
   Phone: +923001234567
   ```
5. Terms checkbox ✅
6. "Create Account" button click karo

**Expected Result:**
- ⏳ Loading indicator dikhega
- ✅ Success message: "Registration successful!"
- ✅ Auto-login hoga
- ✅ Patient Dashboard khulega

**Verify in Backend:**
1. Browser mein: `http://localhost:8000/admin`
2. Login: `admin` / `admin123`
3. Left sidebar → **API** → **Users** click karo
4. **✅ "Test Patient" user dikhai dega!**

---

### **Test 2: User Login**

**Steps:**
1. Dashboard se logout karo
2. Login page pe jao
3. Credentials enter karo:
   ```
   Username: test
   Password: test123
   ```
4. "Login" button click karo

**Expected Result:**
- ✅ Login successful
- ✅ Dashboard khulega with user name displayed

---

### **Test 3: Check Backend Connection**

**Open in Browser:**

1. **Admin Panel:**
   ```
   http://localhost:8000/admin
   ```
   Login: `admin` / `admin123`

2. **API Root:**
   ```
   http://localhost:8000/api/
   ```
   Should show: "Django REST framework" interface

3. **Users API:**
   ```
   http://localhost:8000/api/users/
   ```
   Should show: List of users (need authentication)

---

## 📊 **Database Location:**

**SQLite Database File:**
```
c:\fyp project new milestone\mediconnect_backend\db.sqlite3
```

**View Database:**
- Use **DB Browser for SQLite** (free tool)
- Or check in **Admin Panel**: `http://localhost:8000/admin`

---

## 🔍 **Check Backend Data:**

### **Admin Panel Navigation:**

1. **Users:** API → Users
   - See all registered users
   - Patient/Doctor profiles

2. **Appointments:** API → Appointments
   - All appointment bookings
   - Status: pending, confirmed, completed, cancelled

3. **Medical Records:** API → Medical records
   - Uploaded files and reports

4. **Chat Messages:** API → Chat messages
   - All chat conversations

5. **Orders:**
   - Pharmacy orders
   - Equipment orders

6. **Notifications:** API → Notifications
   - All system notifications

---

## 🎯 **Current Features Working:**

### ✅ **Authentication:**
- [x] Patient Sign Up → Saves to database
- [x] Doctor Sign Up → Saves to database
- [x] Login → JWT token authentication
- [x] Auto token refresh
- [x] Logout

### ⏳ **Next to Implement:**
- [ ] Doctor Search → Load from database
- [ ] Book Appointment → Save to database
- [ ] View Appointments → Fetch from database
- [ ] Chat Messages → Save/load from database
- [ ] Medical Records → Upload/download
- [ ] Pharmacy Orders → Create/track

---

## 🛠️ **Debugging:**

### **Issue: App shows "Connection Error"**

**Check:**
1. Backend server running? (`http://localhost:8000` should open)
2. Emulator/device connected?
3. Check terminal for errors

**Fix:**
```bash
# Restart backend
cd "c:\fyp project new milestone\mediconnect_backend"
venv\Scripts\activate.bat
python manage.py runserver
```

### **Issue: "Failed to register user"**

**Check:**
1. Email already exists? (Use different email)
2. Password too short? (Minimum 8 characters)
3. Backend terminal shows error?

**Check Admin Panel:**
- `http://localhost:8000/admin` → Users
- See if user was created

### **Issue: Backend shows 401 Unauthorized**

**Normal for:**
- API root when not logged in
- This is expected behavior

**Fix:**
- Login from app first
- Then API calls will include JWT token

---

## 📱 **App Flow with Database:**

### **1. Sign Up Flow:**
```
App → User fills form
   ↓
   Sends POST to: /api/auth/register/
   ↓
   Backend creates User + PatientProfile in database
   ↓
   Returns: JWT token + user data
   ↓
   App saves token → Auto login → Dashboard
```

### **2. Login Flow:**
```
App → User enters credentials
   ↓
   Sends POST to: /api/auth/login/
   ↓
   Backend verifies from database
   ↓
   Returns: JWT token + user data
   ↓
   App saves token → Dashboard
```

### **3. Fetch Data Flow:**
```
App → Needs appointments list
   ↓
   Sends GET to: /api/appointments/ (with JWT token)
   ↓
   Backend queries database
   ↓
   Returns: JSON list of appointments
   ↓
   App displays in UI
```

### **4. Save Data Flow:**
```
App → User books appointment
   ↓
   Sends POST to: /api/appointments/create/ (with JWT token)
   ↓
   Backend validates and saves to database
   ↓
   Returns: Success + appointment data
   ↓
   App updates UI
```

---

## 🎊 **Success Indicators:**

✅ **App connected to backend if:**
1. Sign up creates user in admin panel
2. Login works with registered credentials
3. Dashboard shows user name
4. No "Connection Error" messages

✅ **Database working if:**
1. Admin panel shows data
2. db.sqlite3 file exists
3. Data persists after app restart

---

## 💡 **Pro Tips:**

1. **Keep backend running** - Don't close backend terminal
2. **Check admin panel** - Verify all data saves correctly
3. **Clear app data** - If testing, clear app data to test fresh signup
4. **Hot reload** - Press 'r' in Flutter terminal for quick UI updates
5. **Full restart** - Press 'R' for full app restart with state reset

---

## 🔄 **MongoDB Switch (Future):**

**Currently using:** SQLite (simple, fast, no setup)

**To switch to MongoDB later:**
1. Install MongoDB properly
2. Update `settings.py` → DATABASES config
3. Run migrations again
4. Data will move to MongoDB

**No app code changes needed!** Backend API stays same.

---

## 📞 **Support:**

**Check logs:**
- Backend terminal: Django errors/requests
- Flutter terminal: App errors/prints
- Admin panel: Database content

**Common paths:**
- Backend: `c:\fyp project new milestone\mediconnect_backend`
- Flutter: `C:\Users\sehar\AndroidStudioProjects\Mediconnectt`
- Database: `c:\fyp project new milestone\mediconnect_backend\db.sqlite3`

---

## 🎯 **Next Steps:**

1. ✅ Test signup → Check in admin panel
2. ✅ Test login → Verify dashboard
3. 📋 Integrate remaining features (see COMPLETE_INTEGRATION_GUIDE.md)
4. 🚀 Build full app functionality

---

**Your app is NOW CONNECTED to the database!** 🎉

**Test it and let me know the results!** 📸

