# 🔐 Authentication System Documentation

## Overview

This healthcare portal uses **React Context API** for state management and authentication. The system includes login, registration, protected routes, and persistent sessions using localStorage.

---

## 📁 File Structure

```
src/
├── contexts/
│   └── AuthContext.jsx          # Main authentication context
├── hooks/
│   └── useAuth.js              # Custom authentication hooks
├── pages/
│   ├── Login/                  # Login page
│   └── Register/               # Registration page
├── routes/
│   └── index.jsx               # Route configuration with ProtectedRoute
└── utils/
    └── validators.js           # Form validation utilities
```

---

## 🎯 Core Components

### 1. **AuthContext** (`src/contexts/AuthContext.jsx`)

The central authentication provider that manages user state.

**Features:**
- ✅ Login with email/password
- ✅ User registration
- ✅ Automatic session persistence (localStorage)
- ✅ Logout functionality
- ✅ Profile updates
- ✅ Loading states

**API Methods:**

```javascript
const { 
  user,              // Current user object or null
  loading,           // Boolean: true during initial load
  isAuthenticated,   // Boolean: true if user is logged in
  login,            // Function: (email, password) => Promise
  register,         // Function: (userData) => Promise
  logout,           // Function: () => void
  updateProfile     // Function: (updates) => void
} = useAuth();
```

---

### 2. **ProtectedRoute** (`src/routes/index.jsx`)

Wrapper component that protects routes from unauthenticated access.

**Usage Example:**

```jsx
<Route
  path="/dashboard"
  element={
    <ProtectedRoute>
      <Dashboard />
    </ProtectedRoute>
  }
/>
```

**Features:**
- Checks authentication status
- Shows loading spinner during auth check
- Redirects to `/login` if not authenticated
- Preserves attempted URL for post-login redirect

---

### 3. **PublicRoute** (`src/routes/index.jsx`)

Wrapper for login/register pages that redirects authenticated users.

**Usage Example:**

```jsx
<Route
  path="/login"
  element={
    <PublicRoute>
      <Login />
    </PublicRoute>
  }
/>
```

---

## 🚀 Usage Examples

### **Example 1: Login Flow**

```jsx
import { useAuth } from '@contexts/AuthContext';
import { useNavigate } from 'react-router-dom';

function LoginPage() {
  const { login } = useAuth();
  const navigate = useNavigate();

  const handleLogin = async (e) => {
    e.preventDefault();
    
    const result = await login(email, password);
    
    if (result.success) {
      navigate('/dashboard');
    } else {
      alert(result.error);
    }
  };

  return (
    <form onSubmit={handleLogin}>
      {/* form fields */}
    </form>
  );
}
```

---

### **Example 2: Registration Flow**

```jsx
import { useAuth } from '@contexts/AuthContext';

function RegisterPage() {
  const { register } = useAuth();

  const handleRegister = async (formData) => {
    const result = await register({
      name: formData.name,
      email: formData.email,
      password: formData.password,
      phone: formData.phone,
      dateOfBirth: formData.dateOfBirth
    });

    if (result.success) {
      // User automatically logged in after registration
      navigate('/dashboard');
    } else {
      setError(result.error);
    }
  };

  return <form onSubmit={handleRegister}>{/* fields */}</form>;
}
```

---

### **Example 3: Access User Data**

```jsx
import { useAuth } from '@contexts/AuthContext';

function ProfilePage() {
  const { user, updateProfile } = useAuth();

  const handleUpdate = () => {
    updateProfile({
      name: 'New Name',
      phone: '+1 (555) 999-8888'
    });
  };

  return (
    <div>
      <h1>Welcome, {user.name}</h1>
      <p>Email: {user.email}</p>
      <p>Role: {user.role}</p>
      <button onClick={handleUpdate}>Update Profile</button>
    </div>
  );
}
```

---

### **Example 4: Logout**

```jsx
import { useAuth } from '@contexts/AuthContext';
import { useNavigate } from 'react-router-dom';

function Header() {
  const { logout, user } = useAuth();
  const navigate = useNavigate();

  const handleLogout = () => {
    logout();
    navigate('/login');
  };

  return (
    <header>
      <span>Welcome, {user.name}</span>
      <button onClick={handleLogout}>Logout</button>
    </header>
  );
}
```

---

### **Example 5: Protected Component**

```jsx
import { useAuth } from '@contexts/AuthContext';

function Dashboard() {
  const { user, isAuthenticated } = useAuth();

  // Component only renders if wrapped in ProtectedRoute
  // But you can still access auth data

  return (
    <div>
      <h1>Dashboard for {user.name}</h1>
      {/* Dashboard content */}
    </div>
  );
}
```

---

### **Example 6: Custom Auth Hooks**

```jsx
import { useRequireAuth, useUserRole } from '@hooks/useAuth';

function AdminPanel() {
  const { loading } = useRequireAuth(); // Auto-redirects if not authenticated
  const role = useUserRole();

  if (loading) return <div>Loading...</div>;
  
  if (role !== 'admin') {
    return <div>Access Denied</div>;
  }

  return <div>Admin Panel Content</div>;
}
```

---

## 🔑 Demo Credentials

**Pre-configured Demo Account:**
- Email: `demo@healthcare.com`
- Password: `Demo123!`

**Or create a new account:**
- Navigate to `/register`
- Fill in the registration form
- Account will be stored in localStorage

---

## 💾 Data Storage

### **localStorage Keys:**

1. **`healthcare_user`** - Current logged-in user (without password)
2. **`healthcare_registered_users`** - Array of all registered users

### **User Object Structure:**

```javascript
{
  id: "unique-id",
  name: "John Doe",
  email: "john@example.com",
  phone: "+1 (555) 123-4567",
  dateOfBirth: "1990-05-15",
  role: "patient",
  createdAt: "2026-02-03T..."
}
```

---

## 🛡️ Security Best Practices

### **Current Implementation (Development):**
- ✅ Passwords stored in localStorage (for demo purposes)
- ✅ Session persistence
- ✅ Auto-redirect for protected routes

### **Production Recommendations:**
- 🔒 Replace localStorage auth with HTTP-only cookies
- 🔒 Use JWT tokens with refresh mechanism
- 🔒 Implement actual backend API calls
- 🔒 Add CSRF protection
- 🔒 Use HTTPS only
- 🔒 Implement rate limiting
- 🔒 Add password hashing (bcrypt on backend)
- 🔒 Add 2FA support
- 🔒 Implement session timeout

---

## 🧪 Form Validation

Import validators from `utils/validators.js`:

```jsx
import { 
  isValidEmail, 
  validatePassword, 
  isValidPhone,
  isLegalAge 
} from '@utils/validators';

// Usage
if (!isValidEmail(email)) {
  setError('Invalid email format');
}

const passwordCheck = validatePassword(password);
if (!passwordCheck.isValid) {
  setError(passwordCheck.message);
}
```

---

## 🔄 Migration to Production API

Replace mock authentication with real API:

```jsx
// In AuthContext.jsx
const login = async (email, password) => {
  try {
    const response = await fetch('/api/auth/login', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ email, password })
    });
    
    const data = await response.json();
    
    if (response.ok) {
      setUser(data.user);
      // Store JWT token
      localStorage.setItem('auth_token', data.token);
      return { success: true, user: data.user };
    } else {
      throw new Error(data.message);
    }
  } catch (error) {
    return { success: false, error: error.message };
  }
};
```

---

## 📋 Route Configuration

### **Public Routes** (Accessible without login):
- `/login` - Login page
- `/register` - Registration page

### **Protected Routes** (Require authentication):
- `/dashboard` - User dashboard
- `/search` - Find doctors
- `/book` - Book appointments
- `/appointments` - View appointments
- `/profile` - User profile

---

## 🎨 Customization

### **Add New User Fields:**

1. Update registration form in `Register/index.jsx`
2. Update user object in `AuthContext.jsx`
3. Update user interface in `Profile/index.jsx`

### **Add Role-Based Access:**

```jsx
// In routes/index.jsx
const AdminRoute = ({ children }) => {
  const { user, isAuthenticated } = useAuth();
  
  if (!isAuthenticated || user.role !== 'admin') {
    return <Navigate to="/dashboard" />;
  }
  
  return children;
};
```

---

## 🐛 Troubleshooting

**Issue: User logged out after page refresh**
- Check if localStorage is enabled in browser
- Verify `healthcare_user` key exists in localStorage

**Issue: Registration not working**
- Check browser console for errors
- Verify form validation is passing
- Check if email already exists

**Issue: Protected routes not redirecting**
- Ensure `AuthProvider` wraps entire app
- Check route configuration in `routes/index.jsx`

---

## ✅ Testing Checklist

- [ ] User can register with valid data
- [ ] User cannot register with duplicate email
- [ ] User can login with correct credentials
- [ ] User cannot login with wrong credentials
- [ ] Session persists after page refresh
- [ ] Protected routes redirect to login
- [ ] Authenticated users redirected from login/register
- [ ] User can logout successfully
- [ ] User can update profile information

---

## 📞 Support

For issues or questions, refer to:
- Project README
- React Context API documentation
- React Router documentation
