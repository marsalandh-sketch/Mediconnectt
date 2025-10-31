# 🎯 Complete Frontend-Backend Integration Guide

## Mediconnect - Complete Database Integration

Ye guide aapko **step-by-step** batayega ke har page ko backend se kaise connect karna hai.

---

## ✅ **Current Status:**

- ✅ Backend Running: `http://localhost:8000`
- ✅ Database: SQLite with all tables
- ✅ Service Files: All 8 service files created
- ✅ Login/Signup: Backend se connected

---

## 📋 **Integration Roadmap:**

### **Phase 1: User Data (20 min)**
1. Patient Dashboard - Real user data
2. Doctor Dashboard - Real doctor data
3. Profile pages - Backend data

### **Phase 2: Appointments (30 min)**
4. Doctor Search - Real doctors from DB
5. Book Appointment - Save to DB
6. Appointment History - Fetch from DB
7. Appointment Management - Update status

### **Phase 3: Medical Records (20 min)**
8. Upload Medical Records - Save files
9. View Records - Fetch from DB
10. Prescriptions - Doctor creates, Patient views

### **Phase 4: Orders (20 min)**
11. Pharmacy Orders - Create & track
12. Equipment Orders - Create & track
13. Order History - Fetch from DB

### **Phase 5: Communication (30 min)**
14. Chat - Real-time messaging
15. Notifications - Real notifications from DB

---

## 🚀 **Phase 1: User Dashboards Integration**

### **Step 1: Patient Dashboard - Real Stats**

**File to Update:** `lib/patient_dashboard.dart`

**Current Issue:** Dashboard shows dummy data (hardcoded stats)

**Solution:** Fetch real data from backend

#### **Code Changes:**

Find `PatientHomePage` class and update:

```dart
class _PatientHomePageState extends State<PatientHomePage> {
  // Add these variables at top
  bool _isLoading = true;
  Map<String, int> _stats = {
    'total_appointments': 0,
    'pending_appointments': 0,
    'completed_appointments': 0,
  };
  List<dynamic> _upcomingAppointments = [];
  
  @override
  void initState() {
    super.initState();
    _loadDashboardData();
  }
  
  Future<void> _loadDashboardData() async {
    setState(() => _isLoading = true);
    
    // Import at top: import 'services/appointment_service.dart';
    
    // Get appointments
    final appointments = await AppointmentService.getAppointments();
    
    // Calculate stats
    int pending = 0;
    int completed = 0;
    List<dynamic> upcoming = [];
    
    for (var apt in appointments) {
      if (apt['status'] == 'pending' || apt['status'] == 'confirmed') {
        pending++;
        upcoming.add(apt);
      }
      if (apt['status'] == 'completed') {
        completed++;
      }
    }
    
    setState(() {
      _stats = {
        'total_appointments': appointments.length,
        'pending_appointments': pending,
        'completed_appointments': completed,
      };
      _upcomingAppointments = upcoming.take(3).toList();
      _isLoading = false;
    });
  }
  
  // In build method, replace hardcoded stats with _stats
}
```

#### **Quick Stats Cards Update:**

```dart
// Replace hardcoded numbers:
_buildStatCard('Total Appointments', '${_stats['total_appointments']}', Icons.calendar_month, Colors.blue),
_buildStatCard('Pending', '${_stats['pending_appointments']}', Icons.pending, Colors.orange),
_buildStatCard('Completed', '${_stats['completed_appointments']}', Icons.check_circle, Colors.green),
```

#### **Upcoming Appointments List:**

```dart
// Replace dummy list with:
if (_upcomingAppointments.isEmpty) {
  Center(child: Text('No upcoming appointments'))
} else {
  ListView.builder(
    itemCount: _upcomingAppointments.length,
    itemBuilder: (context, index) {
      final apt = _upcomingAppointments[index];
      return AppointmentCard(
        doctorName: 'Dr. ${apt['doctor_details']['first_name']} ${apt['doctor_details']['last_name']}',
        date: apt['appointment_date'],
        time: apt['appointment_time'],
        type: apt['appointment_type'],
        status: apt['status'],
      );
    },
  )
}
```

---

### **Step 2: Doctor Search - Real Doctors**

**File:** `lib/doctor_search_page.dart`

#### **Load Real Doctors:**

```dart
class _DoctorSearchPageState extends State<DoctorSearchPage> {
  List<dynamic> _doctors = [];
  List<dynamic> _filteredDoctors = [];
  bool _isLoading = true;
  String _searchQuery = '';
  
  @override
  void initInit() {
    super.initState();
    _loadDoctors();
  }
  
  Future<void> _loadDoctors() async {
    setState(() => _isLoading = true);
    
    // Import: import 'services/doctor_service.dart';
    final doctors = await DoctorService.getAllDoctors();
    
    setState(() {
      _doctors = doctors;
      _filteredDoctors = doctors;
      _isLoading = false;
    });
  }
  
  void _searchDoctors(String query) {
    setState(() {
      _searchQuery = query;
      _filteredDoctors = _doctors.where((doctor) {
        final name = '${doctor['user']['first_name']} ${doctor['user']['last_name']}'.toLowerCase();
        final specialization = doctor['specialization'].toLowerCase();
        return name.contains(query.toLowerCase()) || 
               specialization.contains(query.toLowerCase());
      }).toList();
    });
  }
  
  // In build, use _filteredDoctors to show list
}
```

#### **Doctor Card with Real Data:**

```dart
Widget _buildDoctorCard(dynamic doctor) {
  final user = doctor['user'];
  
  return Card(
    child: ListTile(
      leading: CircleAvatar(
        backgroundImage: user['profile_picture'] != null 
          ? NetworkImage(user['profile_picture'])
          : null,
        child: user['profile_picture'] == null 
          ? Text(user['first_name'][0])
          : null,
      ),
      title: Text('Dr. ${user['first_name']} ${user['last_name']}'),
      subtitle: Column(
        crossAxisAlignment: CrossAxisAlignment.start,
        children: [
          Text(doctor['specialization']),
          Row(
            children: [
              Icon(Icons.star, size: 16, color: Colors.amber),
              Text(' ${doctor['rating'].toStringAsFixed(1)} (${doctor['total_reviews']} reviews)'),
            ],
          ),
          Text('Fee: Rs ${doctor['consultation_fee']}'),
        ],
      ),
      trailing: ElevatedButton(
        onPressed: () => _bookAppointment(doctor),
        child: Text('Book'),
      ),
    ),
  );
}
```

---

### **Step 3: Book Appointment - Save to Database**

#### **Booking Function:**

```dart
Future<void> _bookAppointment(dynamic doctor) async {
  // Show date picker
  final date = await showDatePicker(
    context: context,
    initialDate: DateTime.now(),
    firstDate: DateTime.now(),
    lastDate: DateTime.now().add(Duration(days: 30)),
  );
  
  if (date == null) return;
  
  // Show time picker
  final time = await showTimePicker(
    context: context,
    initialTime: TimeOfDay.now(),
  );
  
  if (time == null) return;
  
  // Show appointment type dialog
  final type = await showDialog<String>(
    context: context,
    builder: (context) => AlertDialog(
      title: Text('Select Appointment Type'),
      content: Column(
        mainAxisSize: MainAxisSize.min,
        children: [
          ListTile(
            title: Text('Online Consultation'),
            onTap: () => Navigator.pop(context, 'online'),
          ),
          ListTile(
            title: Text('Home Visit'),
            onTap: () => Navigator.pop(context, 'home_visit'),
          ),
        ],
      ),
    ),
  );
  
  if (type == null) return;
  
  // Format date and time
  final appointmentDate = '${date.year}-${date.month.toString().padLeft(2, '0')}-${date.day.toString().padLeft(2, '0')}';
  final appointmentTime = '${time.hour.toString().padLeft(2, '0')}:${time.minute.toString().padLeft(2, '0')}';
  
  // Show loading
  showDialog(
    context: context,
    barrierDismissible: false,
    builder: (context) => Center(child: CircularProgressIndicator()),
  );
  
  // Import: import 'services/appointment_service.dart';
  
  // Create appointment
  final result = await AppointmentService.createAppointment(
    doctorId: doctor['user']['id'],
    appointmentType: type,
    appointmentDate: appointmentDate,
    appointmentTime: appointmentTime,
    fee: doctor[type == 'online' ? 'consultation_fee' : 'home_visit_fee'].toString(),
    symptoms: '', // Can add symptoms input dialog
  );
  
  Navigator.pop(context); // Close loading
  
  if (result['success']) {
    // Show success
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text('Appointment booked successfully!'),
        backgroundColor: Colors.green,
      ),
    );
    
    // Navigate to appointments page
    Navigator.pushNamed(context, '/patient_appointments');
  } else {
    // Show error
    ScaffoldMessenger.of(context).showSnackBar(
      SnackBar(
        content: Text(result['error'] ?? 'Failed to book appointment'),
        backgroundColor: Colors.red,
      ),
    );
  }
}
```

---

### **Step 4: Appointment History - Real Data**

**File:** `lib/appointment_history_page.dart`

```dart
class _AppointmentHistoryPageState extends State<AppointmentHistoryPage> {
  List<dynamic> _appointments = [];
  bool _isLoading = true;
  String _filter = 'all'; // all, pending, completed, cancelled
  
  @override
  void initState() {
    super.initState();
    _loadAppointments();
  }
  
  Future<void> _loadAppointments() async {
    setState(() => _isLoading = true);
    
    final appointments = await AppointmentService.getAppointments();
    
    setState(() {
      _appointments = appointments;
      _isLoading = false;
    });
  }
  
  List<dynamic> get _filteredAppointments {
    if (_filter == 'all') return _appointments;
    return _appointments.where((apt) => apt['status'] == _filter).toList();
  }
  
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text('Appointment History'),
        actions: [
          PopupMenuButton<String>(
            onSelected: (value) => setState(() => _filter = value),
            itemBuilder: (context) => [
              PopupMenuItem(value: 'all', child: Text('All')),
              PopupMenuItem(value: 'pending', child: Text('Pending')),
              PopupMenuItem(value: 'confirmed', child: Text('Confirmed')),
              PopupMenuItem(value: 'completed', child: Text('Completed')),
              PopupMenuItem(value: 'cancelled', child: Text('Cancelled')),
            ],
          ),
        ],
      ),
      body: _isLoading
        ? Center(child: CircularProgressIndicator())
        : _filteredAppointments.isEmpty
          ? Center(child: Text('No appointments found'))
          : ListView.builder(
              itemCount: _filteredAppointments.length,
              itemBuilder: (context, index) {
                final apt = _filteredAppointments[index];
                return _buildAppointmentCard(apt);
              },
            ),
    );
  }
  
  Widget _buildAppointmentCard(dynamic appointment) {
    final doctor = appointment['doctor_details'];
    
    return Card(
      margin: EdgeInsets.all(8),
      child: ListTile(
        leading: CircleAvatar(
          child: Text('Dr'),
        ),
        title: Text('Dr. ${doctor['first_name']} ${doctor['last_name']}'),
        subtitle: Column(
          crossAxisAlignment: CrossAxisAlignment.start,
          children: [
            Text('Date: ${appointment['appointment_date']}'),
            Text('Time: ${appointment['appointment_time']}'),
            Text('Type: ${appointment['appointment_type']}'),
            Text('Fee: Rs ${appointment['fee']}'),
          ],
        ),
        trailing: _buildStatusChip(appointment['status']),
        onTap: () => _showAppointmentDetails(appointment),
      ),
    );
  }
  
  Widget _buildStatusChip(String status) {
    Color color;
    switch (status) {
      case 'pending':
        color = Colors.orange;
        break;
      case 'confirmed':
        color = Colors.blue;
        break;
      case 'completed':
        color = Colors.green;
        break;
      case 'cancelled':
        color = Colors.red;
        break;
      default:
        color = Colors.grey;
    }
    
    return Chip(
      label: Text(status.toUpperCase(), style: TextStyle(color: Colors.white)),
      backgroundColor: color,
    );
  }
  
  void _showAppointmentDetails(dynamic appointment) {
    showDialog(
      context: context,
      builder: (context) => AlertDialog(
        title: Text('Appointment Details'),
        content: Column(
          mainAxisSize: MainAxisSize.min,
          children: [
            Text('Status: ${appointment['status']}'),
            SizedBox(height: 8),
            if (appointment['symptoms'].isNotEmpty)
              Text('Symptoms: ${appointment['symptoms']}'),
            if (appointment['notes'].isNotEmpty)
              Text('Notes: ${appointment['notes']}'),
            SizedBox(height: 16),
            if (appointment['status'] == 'pending')
              ElevatedButton(
                onPressed: () => _cancelAppointment(appointment['id']),
                style: ElevatedButton.styleFrom(backgroundColor: Colors.red),
                child: Text('Cancel Appointment'),
              ),
          ],
        ),
        actions: [
          TextButton(
            onPressed: () => Navigator.pop(context),
            child: Text('Close'),
          ),
        ],
      ),
    );
  }
  
  Future<void> _cancelAppointment(int appointmentId) async {
    Navigator.pop(context); // Close dialog
    
    final success = await AppointmentService.cancelAppointment(appointmentId);
    
    if (success) {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Appointment cancelled'), backgroundColor: Colors.green),
      );
      _loadAppointments(); // Refresh list
    } else {
      ScaffoldMessenger.of(context).showSnackBar(
        SnackBar(content: Text('Failed to cancel'), backgroundColor: Colors.red),
      );
    }
  }
}
```

---

## 🎯 **Implementation Steps:**

### **Step-by-Step Process:**

#### **Step 1: Update Patient Dashboard (15 min)**
1. Open `lib/patient_dashboard.dart`
2. Add imports at top
3. Add state variables
4. Add `_loadDashboardData()` method
5. Update stats cards
6. Test: Restart app, check dashboard shows real data

#### **Step 2: Update Doctor Search (15 min)**
1. Open `lib/doctor_search_page.dart`
2. Add `_loadDoctors()` method
3. Replace dummy data with real data
4. Test: Search doctors, should show real doctors from DB

#### **Step 3: Book Appointment (20 min)**
1. Add `_bookAppointment()` method
2. Test: Book an appointment
3. Check in admin panel: Should see new appointment

#### **Step 4: Appointment History (20 min)**
1. Update `lib/appointment_history_page.dart`
2. Load real appointments
3. Add cancel functionality
4. Test: View history, cancel appointment

---

## 📋 **Testing Checklist:**

After each step:

- [ ] Backend server running
- [ ] Flutter app running
- [ ] No errors in console
- [ ] Data shows in app
- [ ] Data saves to database
- [ ] Admin panel shows data

---

## 🔄 **Next Phases:**

**Phase 2:** Medical Records & Prescriptions  
**Phase 3:** Pharmacy & Equipment Orders  
**Phase 4:** Chat & Notifications  

---

## 💡 **Pro Tips:**

1. **Backend must be running** - `python manage.py runserver`
2. **Restart app** after code changes
3. **Check admin panel** to verify data
4. **Console errors** - check terminal for debugging

---

**Start with Phase 1, then move to next phases!** 🚀

