# 🧭 React Router v7 Navigation Guide

## Overview

Your Healthcare Portal uses **React Router v7** with advanced routing features including lazy loading, protected routes, nested layouts, and error boundaries.

---

## 📁 Route Structure

```
/ (root)
├── /login (public)
├── /register (public)
└── / (protected layout)
    ├── /dashboard
    ├── /search
    ├── /book
    ├── /appointments
    └── /profile
```

---

## 🎯 All Routes

### **Public Routes** (No authentication required)
| Route | Component | Description |
|-------|-----------|-------------|
| `/login` | Login | User login page |
| `/register` | Register | New user registration |

### **Protected Routes** (Authentication required)
| Route | Component | Description |
|-------|-----------|-------------|
| `/` | → Redirect | Redirects to `/dashboard` |
| `/dashboard` | Dashboard | Main dashboard with stats and quick actions |
| `/search` | Search | Find doctors by specialty |
| `/book` | BookAppointment | Book new appointment form |
| `/appointments` | Appointments | View all appointments (upcoming & past) |
| `/profile` | Profile | User profile management |
| `*` (any) | NotFound | 404 error page |

---

## 🔐 Route Protection

### **ProtectedRoute Component**

Wraps authenticated pages and enforces login requirement:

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

**Behavior:**
- ✅ Shows loading spinner while checking auth
- ✅ Redirects to `/login` if not authenticated
- ✅ Renders component if authenticated

### **PublicRoute Component**

Wraps login/register pages to redirect already-authenticated users:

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

**Behavior:**
- ✅ Redirects to `/dashboard` if already logged in
- ✅ Shows page if not authenticated

---

## 🎨 Layout System

### **MainLayout Component**

All protected routes use a shared layout:

```jsx
<MainLayout>
  <Outlet /> {/* Child routes render here */}
</MainLayout>
```

**Layout includes:**
- **Header** - Logo, user info, logout button
- **Sidebar** - Navigation menu
- **Main Content** - Page content area

### **Layout Structure:**

```
┌─────────────────────────────────────┐
│         Header (Fixed)              │
├────────┬────────────────────────────┤
│        │                            │
│ Side   │    Main Content            │
│ bar    │    (Outlet)                │
│        │                            │
│ (Nav)  │    Page components         │
│        │    render here             │
│        │                            │
└────────┴────────────────────────────┘
```

---

## ⚡ Lazy Loading

All page components are lazy-loaded for optimal performance:

```jsx
const Dashboard = lazy(() => import('@pages/Dashboard'));
const Search = lazy(() => import('@pages/Search'));
// ... etc
```

**Benefits:**
- ✅ Code splitting - smaller initial bundle
- ✅ Faster page loads
- ✅ On-demand loading
- ✅ Better performance

**Loading Fallback:**
```jsx
<Suspense fallback={<LoadingSpinner />}>
  <Routes>
    {/* routes */}
  </Routes>
</Suspense>
```

---

## 🧩 Navigation Components

### **1. Sidebar Navigation**

Located at: `src/components/layout/Sidebar.jsx`

```jsx
const navItems = [
  { path: '/dashboard', label: 'Dashboard', icon: '📊' },
  { path: '/search', label: 'Find Doctors', icon: '🔍' },
  { path: '/book', label: 'Book Appointment', icon: '📅' },
  { path: '/appointments', label: 'My Appointments', icon: '📋' },
  { path: '/profile', label: 'Profile', icon: '👤' },
];
```

**Features:**
- Active route highlighting
- Icon + label display
- Hover effects
- Mobile responsive (hidden on small screens)

### **2. Header Navigation**

Located at: `src/components/layout/Header.jsx`

**Features:**
- Healthcare Portal logo (links to dashboard)
- User avatar and info
- Logout button
- Sticky positioning

---

## 🔄 Navigation Methods

### **Programmatic Navigation:**

```jsx
import { useNavigate } from 'react-router-dom';

function MyComponent() {
  const navigate = useNavigate();
  
  // Navigate to route
  navigate('/dashboard');
  
  // Navigate with replace (no history)
  navigate('/login', { replace: true });
  
  // Go back
  navigate(-1);
  
  // Pass state
  navigate('/book', { state: { doctorId: '123' } });
}
```

### **Link Navigation:**

```jsx
import { Link, NavLink } from 'react-router-dom';

// Standard link
<Link to="/dashboard">Dashboard</Link>

// Link with state
<Link to="/book" state={{ doctor: doctorData }}>
  Book
</Link>

// NavLink (auto-active class)
<NavLink 
  to="/dashboard"
  className={({ isActive }) => isActive ? 'active' : ''}
>
  Dashboard
</NavLink>
```

---

## 📄 Usage Examples

### **Example 1: Navigate After Login**

```jsx
// In Login page
import { useNavigate } from 'react-router-dom';
import { useAuth } from '@contexts/AuthContext';

function Login() {
  const navigate = useNavigate();
  const { login } = useAuth();
  
  const handleLogin = async (e) => {
    e.preventDefault();
    const result = await login(email, password);
    
    if (result.success) {
      navigate('/dashboard'); // ✅ Redirect after login
    }
  };
}
```

### **Example 2: Conditional Redirect**

```jsx
// Redirect based on user role
import { useAuth } from '@contexts/AuthContext';
import { Navigate } from 'react-router-dom';

function AdminPanel() {
  const { user } = useAuth();
  
  if (user.role !== 'admin') {
    return <Navigate to="/dashboard" replace />;
  }
  
  return <div>Admin Content</div>;
}
```

### **Example 3: Access Route State**

```jsx
// Pass data via navigation state
navigate('/book', { 
  state: { 
    doctor: { id: '1', name: 'Dr. Smith' } 
  } 
});

// Access in destination component
import { useLocation } from 'react-router-dom';

function BookAppointment() {
  const location = useLocation();
  const doctor = location.state?.doctor;
  
  console.log(doctor); // { id: '1', name: 'Dr. Smith' }
}
```

### **Example 4: Get Current Route**

```jsx
import { useLocation } from 'react-router-dom';

function MyComponent() {
  const location = useLocation();
  
  console.log(location.pathname); // "/dashboard"
  console.log(location.search);   // "?tab=overview"
  console.log(location.state);    // passed state
}
```

### **Example 5: Route Parameters**

```jsx
// Define route with params
<Route path="/doctor/:id" element={<DoctorProfile />} />

// Access params
import { useParams } from 'react-router-dom';

function DoctorProfile() {
  const { id } = useParams();
  console.log(id); // "123"
}
```

---

## 🛠️ Adding New Routes

### **Step 1: Create Page Component**

```jsx
// src/pages/NewPage/index.jsx
function NewPage() {
  return <div>New Page Content</div>;
}

export default NewPage;
```

### **Step 2: Add Lazy Import**

```jsx
// src/routes/index.jsx
const NewPage = lazy(() => import('@pages/NewPage'));
```

### **Step 3: Add Route**

```jsx
// Inside MainLayout protected routes
<Route path="/new-page" element={<NewPage />} />
```

### **Step 4: Add to Sidebar (Optional)**

```jsx
// src/components/layout/Sidebar.jsx
const navItems = [
  // ... existing items
  { path: '/new-page', label: 'New Page', icon: '✨' },
];
```

---

## 🚨 Error Handling

### **404 Not Found Page**

Any undefined route shows the NotFound component:

```jsx
<Route path="*" element={<NotFound />} />
```

### **Loading States**

While lazy components load:

```jsx
<Suspense fallback={<LoadingSpinner />}>
  {/* Routes */}
</Suspense>
```

### **Auth Loading States**

During authentication check:

```jsx
const ProtectedRoute = ({ children }) => {
  const { isAuthenticated, loading } = useAuth();

  if (loading) {
    return <LoadingSpinner />; // ✅ Show spinner
  }

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return children;
};
```

---

## 📱 Responsive Navigation

### **Desktop** (> 768px)
- Full sidebar visible
- Header with all elements
- Main content with left margin for sidebar

### **Mobile** (< 768px)
- Sidebar hidden
- Hamburger menu (can be added)
- Full-width main content
- Compact header

---

## 🔍 Route Testing Checklist

- [ ] Public routes accessible without login
- [ ] Protected routes redirect to login
- [ ] Authenticated users redirected from login
- [ ] Sidebar active states work correctly
- [ ] Lazy loading shows spinner
- [ ] 404 page shows for invalid routes
- [ ] Back/forward browser buttons work
- [ ] Route state passing works
- [ ] Logout redirects to login

---

## 🎯 Quick Reference

### **Navigation Hooks**
```jsx
import { 
  useNavigate,    // Programmatic navigation
  useLocation,    // Current location info
  useParams,      // URL parameters
  useSearchParams // Query strings
} from 'react-router-dom';
```

### **Navigation Components**
```jsx
import { 
  Link,           // Standard link
  NavLink,        // Link with active state
  Navigate,       // Redirect component
  Outlet          // Nested route rendering
} from 'react-router-dom';
```

---

## 🚀 Performance Tips

1. **Lazy load all pages** ✅ Already implemented
2. **Use code splitting** ✅ Automatic with lazy()
3. **Prefetch on hover** (optional enhancement)
4. **Memoize route guards** (optional optimization)

---

## 📦 Route File Structure

```
src/
├── routes/
│   └── index.jsx              # ✅ Main route configuration
├── components/
│   └── layout/
│       ├── MainLayout.jsx     # ✅ Shared layout
│       ├── Header.jsx         # ✅ Top navigation
│       └── Sidebar.jsx        # ✅ Side navigation
└── pages/                     # ✅ All lazy-loaded pages
    ├── Dashboard/
    ├── Search/
    ├── BookAppointment/
    ├── Appointments/
    ├── Profile/
    ├── Login/
    ├── Register/
    └── NotFound/
```

---

## 🎓 Best Practices

✅ **Always use lazy loading** for pages  
✅ **Wrap routes in Suspense** with fallback  
✅ **Use ProtectedRoute** for authenticated pages  
✅ **Use NavLink** for active state styling  
✅ **Pass data via state** instead of URL when possible  
✅ **Use replace** for redirects to avoid history pollution  
✅ **Handle loading states** gracefully  

---

## 🔧 Troubleshooting

**Issue: Routes not working**
- Check BrowserRouter wraps App component
- Verify route paths start with `/`

**Issue: Protected routes not redirecting**
- Ensure AuthProvider wraps Routes
- Check useAuth hook returns correct values

**Issue: Lazy loading errors**
- Verify file paths in lazy imports
- Check default exports in page components

**Issue: Active styles not working**
- Use NavLink instead of Link
- Verify className function syntax

---

## ✨ Your Navigation is Ready!

All routes are configured and working:
- ✅ Lazy loading enabled
- ✅ Protected routing active
- ✅ Layout with Header + Sidebar
- ✅ Error page (404)
- ✅ Loading fallbacks
- ✅ All 5 main pages created

**Start the app:**
```bash
npm run dev
```

Navigate to `http://localhost:3000` and test all routes!
