# JSON Server Setup

## 🚀 Quick Start

JSON Server is now set up to provide a REST API for your healthcare portal.

### Start the servers:

**Option 1: Start both (recommended):**
```bash
npm run dev:all
```

**Option 2: Start separately:**
```bash
# Terminal 1 - JSON Server
npm run server

# Terminal 2 - Vite Dev Server
npm run dev
```

## 📍 Access Points

- **Frontend:** http://localhost:5173
- **JSON Server API:** http://localhost:3001
- **Sample Data:** [db.json](db.json)

## 🌐 Available Endpoints

### Users
- `GET /users` - Get all users
- `GET /users/:id` - Get user by ID
- `POST /users` - Create user
- `PUT /users/:id` - Update user
- `DELETE /users/:id` - Delete user

### Doctors
- `GET /doctors` - Get all doctors
- `GET /doctors/:id` - Get doctor by ID
- `GET /doctors?specialty=Cardiology` - Filter by specialty
- `GET /doctors?location=Brooklyn` - Filter by location
- `GET /doctors?_sort=rating&_order=desc` - Sort by rating

### Appointments
- `GET /appointments` - Get all appointments
- `GET /appointments?userId=1` - Get user's appointments
- `POST /appointments` - Create appointment
- `PATCH /appointments/:id` - Update appointment
- `DELETE /appointments/:id` - Delete appointment

### Vitals
- `GET /vitals` - Get all vitals
- `GET /vitals?userId=1` - Get user's vitals
- `POST /vitals` - Add vital record

### Lab Tests
- `GET /labTests` - Get all lab tests
- `GET /labTests?userId=1` - Get user's lab tests

### Prescriptions
- `GET /prescriptions` - Get all prescriptions
- `GET /prescriptions?userId=1` - Get user's prescriptions

## 🔍 Query Examples

### Filter doctors by specialty
```bash
curl http://localhost:3001/doctors?specialty=Cardiology
```

### Get user appointments
```bash
curl http://localhost:3001/appointments?userId=1
```

### Search doctors by name
```bash
curl http://localhost:3001/doctors?name_like=Sarah
```

### Sort and limit results
```bash
curl http://localhost:3001/doctors?_sort=rating&_order=desc&_limit=3
```

### Get doctor with related appointments
```bash
curl http://localhost:3001/doctors/1?_embed=appointments
```

## 📊 Sample Data Included

- **2 Users** (including demo user)
- **6 Doctors** across different specialties
- **4 Appointments** (scheduled & completed)
- **3 Vital Records**
- **2 Lab Tests**
- **2 Prescriptions**

## 🔑 Demo Login

- **Email:** demo@healthcare.com
- **Password:** Demo123!
- **User ID:** 1

## 💾 Data Persistence

All data is stored in `db.json`. Changes made through the API are automatically saved to this file.

**To reset data:**
```bash
git checkout db.json
```

## 🎯 JSON Server Features

### Filtering
```
GET /doctors?specialty=Cardiology
GET /doctors?location=Brooklyn&availability=true
```

### Pagination
```
GET /doctors?_page=1&_limit=10
```

### Sorting
```
GET /doctors?_sort=rating&_order=desc
GET /doctors?_sort=experience,rating&_order=desc,asc
```

### Full-text Search
```
GET /doctors?q=cardiology
```

### Relationships
```
GET /appointments?_expand=doctor
GET /doctors/1?_embed=appointments
```

### Operators
```
GET /doctors?experience_gte=10
GET /doctors?consultationFee_lte=200
GET /doctors?rating_ne=4.5
```

## 🛠️ Customize the API

Edit `db.json` to:
- Add more sample data
- Modify existing records
- Add new resource collections

## 📝 Routes Configuration (Optional)

Create `routes.json` for custom routes:
```json
{
  "/api/*": "/$1",
  "/auth/login": "/users?email=:email",
  "/doctors/search": "/doctors?q=:q"
}
```

Then run with:
```bash
json-server --watch db.json --routes routes.json --port 3001
```

## 🚫 CORS

JSON Server automatically handles CORS, so your frontend can make requests without issues.

## 🔄 Watching for Changes

JSON Server watches `db.json` for changes. If you edit the file manually, the API will automatically reload.

## 📚 Documentation

For more JSON Server features, visit:
https://github.com/typicode/json-server

---

**Your JSON Server API is ready to use!** 🎉
