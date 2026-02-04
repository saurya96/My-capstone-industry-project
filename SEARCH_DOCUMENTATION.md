# 🔍 Doctor Search with React Query - Complete Guide

## Overview

The Doctor Search page uses **React Query (TanStack Query)** for efficient data fetching with automatic caching, background updates, and loading states.

---

## 🎯 Features Implemented

✅ **Search by name, specialty, or hospital**  
✅ **Filter by specialty dropdown**  
✅ **Filter by location**  
✅ **Filter by availability (Available Today)**  
✅ **Sort by rating, experience, or consultation fee**  
✅ **Automatic caching (5 minutes fresh, 10 minutes cached)**  
✅ **Loading states and error handling**  
✅ **Background refetch indicators**  
✅ **Optimistic UI updates**  

---

## 📦 React Query Hook: `useDoctors`

### **Location:** `src/services/api.js`

```javascript
export const useDoctors = (filters = {}) => {
  return useQuery({
    queryKey: ['doctors', filters],
    queryFn: async () => {
      // Fetch doctors with filters applied
      // Returns filtered and sorted array
    },
    staleTime: 5 * 60 * 1000,      // 5 min fresh
    cacheTime: 10 * 60 * 1000,     // 10 min cached
    refetchOnWindowFocus: false,   // Don't refetch on tab focus
  });
};
```

### **Filter Options:**

| Filter | Type | Description |
|--------|------|-------------|
| `search` | string | Search by name, specialty, or hospital |
| `specialty` | string | Filter by exact specialty |
| `location` | string | Filter by location (partial match) |
| `availableToday` | boolean | Show only doctors available today |
| `sortBy` | string | Sort by: 'rating', 'experience', 'fee' |

---

## 💻 Usage Examples

### **Example 1: Basic Search**

```jsx
import { useDoctors } from '@services/api';

function DoctorList() {
  const { data: doctors, isLoading, error } = useDoctors();

  if (isLoading) return <div>Loading...</div>;
  if (error) return <div>Error loading doctors</div>;

  return (
    <div>
      {doctors.map(doctor => (
        <div key={doctor.id}>{doctor.name}</div>
      ))}
    </div>
  );
}
```

---

### **Example 2: Search with Filters**

```jsx
import { useState, useMemo } from 'react';
import { useDoctors } from '@services/api';

function SearchPage() {
  const [searchTerm, setSearchTerm] = useState('');
  const [specialty, setSpecialty] = useState('');
  const [location, setLocation] = useState('');

  // Build filters object (memoized)
  const filters = useMemo(() => ({
    search: searchTerm,
    specialty: specialty,
    location: location,
  }), [searchTerm, specialty, location]);

  // React Query automatically caches based on filters
  const { data: doctors, isLoading } = useDoctors(filters);

  return (
    <div>
      <input 
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
        placeholder="Search doctors..."
      />
      {/* Results render here */}
    </div>
  );
}
```

---

### **Example 3: Available Today Filter**

```jsx
const { data: availableDoctors } = useDoctors({ 
  availableToday: true 
});

// Shows only doctors with availableToday === true
```

---

### **Example 4: Sort by Rating**

```jsx
const { data: topDoctors } = useDoctors({ 
  sortBy: 'rating' 
});

// Returns doctors sorted by highest rating first
```

---

### **Example 5: Multiple Filters Combined**

```jsx
const filters = {
  specialty: 'Cardiology',
  location: 'New York',
  availableToday: true,
  sortBy: 'experience'
};

const { data: doctors } = useDoctors(filters);

// Returns:
// - Only Cardiologists
// - In New York
// - Available today
// - Sorted by most experience
```

---

### **Example 6: Custom Hook Wrapper**

```jsx
// src/hooks/useDoctors.js
import { useDoctors } from '@services/api';

export const useDoctorSearch = (filters) => {
  const { 
    data: doctors, 
    isLoading, 
    isFetching,  // Background refetch indicator
    error,
    refetch      // Manual refetch function
  } = useDoctors(filters);

  return {
    doctors: doctors || [],
    isLoading,
    isFetching,
    error,
    refetch,
    hasResults: doctors && doctors.length > 0,
  };
};

// Usage:
const { doctors, isLoading, hasResults } = useDoctorSearch({
  specialty: 'Cardiology'
});
```

---

## 🎨 Doctor Data Structure

```javascript
{
  id: '1',
  name: 'Dr. Sarah Johnson',
  specialty: 'Cardiology',
  rating: 4.8,                    // 0-5 rating
  experience: 15,                 // Years of experience
  location: 'New York, NY',
  hospital: 'Mount Sinai Hospital',
  education: 'Harvard Medical School',
  availableToday: true,           // Boolean
  nextAvailable: '2026-02-04',    // Date string
  consultationFee: 150,           // USD
  languages: ['English', 'Spanish'],
  about: 'Specialized in cardiovascular...',
}
```

---

## 📊 React Query Benefits

### **1. Automatic Caching**

```javascript
// First call - fetches from API
const { data } = useDoctors({ specialty: 'Cardiology' });

// Second call with same filters - returns from cache instantly
const { data } = useDoctors({ specialty: 'Cardiology' });
```

### **2. Background Updates**

```javascript
const { data, isFetching } = useDoctors(filters);

// isLoading: true on initial fetch
// isFetching: true when refetching in background
// User sees cached data while fresh data loads
```

### **3. Deduplication**

```javascript
// Multiple components can call useDoctors simultaneously
// React Query deduplicates and makes only ONE API call

function Component1() {
  const { data } = useDoctors();
}

function Component2() {
  const { data } = useDoctors(); // Uses same request
}
```

### **4. Cache Invalidation**

```javascript
import { useQueryClient } from '@tanstack/react-query';

function MyComponent() {
  const queryClient = useQueryClient();
  
  const refreshDoctors = () => {
    queryClient.invalidateQueries({ queryKey: ['doctors'] });
  };
  
  return <button onClick={refreshDoctors}>Refresh</button>;
}
```

---

## 🔄 Loading States

### **Initial Loading:**

```jsx
const { data, isLoading } = useDoctors();

if (isLoading) {
  return <LoadingSpinner />;
}

return <DoctorList doctors={data} />;
```

### **Background Refetch:**

```jsx
const { data, isFetching } = useDoctors();

return (
  <div>
    {isFetching && <span>Updating...</span>}
    <DoctorList doctors={data} />
  </div>
);
```

### **Error Handling:**

```jsx
const { data, error, isError } = useDoctors();

if (isError) {
  return <ErrorMessage message={error.message} />;
}

return <DoctorList doctors={data} />;
```

---

## 🎯 Search Page Component Structure

```
SearchPage
├── Search Header
│   ├── Title & Description
│   └── Results Count (with fetching indicator)
│
├── Filters Container
│   ├── Search Bar (with clear button)
│   ├── Advanced Filters (collapsible)
│   │   ├── Specialty dropdown
│   │   ├── Location dropdown
│   │   ├── Sort by dropdown
│   │   └── Available Today checkbox
│   └── Quick Specialty Chips
│
└── Results Grid
    ├── Loading State (spinner)
    ├── Error State
    ├── Empty State (no results)
    └── Doctor Cards
        ├── Avatar & Availability Badge
        ├── Name & Specialty
        ├── Rating & Experience
        ├── Hospital & Location
        ├── Consultation Fee
        ├── Next Available Date
        └── Action Buttons
```

---

## 🎨 UI Features

### **1. Search Input with Clear**

```jsx
<div className="search-input-wrapper">
  <span className="search-icon">🔍</span>
  <input
    value={searchTerm}
    onChange={(e) => setSearchTerm(e.target.value)}
    placeholder="Search..."
  />
  {searchTerm && (
    <button onClick={() => setSearchTerm('')}>✕</button>
  )}
</div>
```

### **2. Filter Badge Counter**

```jsx
<button className="filter-toggle">
  Filters
  {hasActiveFilters && (
    <span className="filter-badge">
      {activeFilterCount}
    </span>
  )}
</button>
```

### **3. Availability Status**

```jsx
{doctor.availableToday ? (
  <span className="availability-badge available">
    ✓ Available Today
  </span>
) : (
  <div className="next-available">
    Next: {formatDate(doctor.nextAvailable)}
  </div>
)}
```

### **4. Hover Effects**

```css
.doctor-card:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 15px rgba(0, 0, 0, 0.1);
}
```

---

## 🚀 Performance Optimizations

### **1. useMemo for Filters**

```jsx
const filters = useMemo(() => ({
  search: searchTerm,
  specialty: specialty,
  location: location,
}), [searchTerm, specialty, location]);

// Prevents unnecessary re-renders
const { data } = useDoctors(filters);
```

### **2. Debounced Search (Optional)**

```jsx
import { useDebounce } from '@hooks/useDebounce';

const [search, setSearch] = useState('');
const debouncedSearch = useDebounce(search, 500); // 500ms delay

const { data } = useDoctors({ search: debouncedSearch });
```

### **3. Lazy Loading Images**

```jsx
<img 
  src={doctor.image} 
  loading="lazy" 
  alt={doctor.name}
/>
```

---

## 🧪 Testing Examples

### **Test: Search Functionality**

```javascript
test('filters doctors by search term', async () => {
  const { result } = renderHook(() => 
    useDoctors({ search: 'Sarah' })
  );
  
  await waitFor(() => {
    expect(result.current.data).toHaveLength(1);
    expect(result.current.data[0].name).toBe('Dr. Sarah Johnson');
  });
});
```

### **Test: Availability Filter**

```javascript
test('filters available doctors', async () => {
  const { result } = renderHook(() => 
    useDoctors({ availableToday: true })
  );
  
  await waitFor(() => {
    expect(result.current.data.every(d => d.availableToday)).toBe(true);
  });
});
```

---

## 📱 Mobile Responsive

- **Desktop:** 3-column grid
- **Tablet:** 2-column grid
- **Mobile:** Single column, stacked filters

```css
@media (max-width: 768px) {
  .doctors-grid {
    grid-template-columns: 1fr;
  }
  
  .search-bar {
    flex-direction: column;
  }
}
```

---

## 🔧 API Integration (Production)

To connect to real backend API:

```javascript
// src/services/api.js
export const useDoctors = (filters) => {
  return useQuery({
    queryKey: ['doctors', filters],
    queryFn: async () => {
      const params = new URLSearchParams(filters);
      const response = await api.get(`/doctors?${params}`);
      return response.data;
    },
    staleTime: 5 * 60 * 1000,
  });
};
```

---

## 📊 Query Keys Explained

React Query uses query keys to cache and identify queries:

```javascript
['doctors']                          // All doctors
['doctors', { specialty: 'Cardiology' }]  // Filtered doctors
['doctor', '123']                    // Single doctor
```

Each unique key combination creates a separate cache entry.

---

## ✨ Summary

The Doctor Search page demonstrates:

✅ **React Query integration** with caching  
✅ **Advanced filtering** (search, specialty, location, availability)  
✅ **Sorting options** (rating, experience, fee)  
✅ **Loading states** (initial + background)  
✅ **Error handling**  
✅ **Responsive design**  
✅ **Performance optimization**  
✅ **Professional UI/UX**  

All ready to use! Start the app with:

```bash
npm run dev
```

Navigate to `/search` to see it in action! 🚀
