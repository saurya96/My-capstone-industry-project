# Medical Records Dashboard

## Overview
Comprehensive medical records management system with vitals tracking, lab results, and prescription management.

## Features

### 📊 Overview Tab
- **Current Vitals Summary**: Real-time display of key health metrics
  - Blood Pressure (systolic/diastolic)
  - Heart Rate (bpm)
  - Blood Sugar (mg/dL)
  - Weight (lbs)
- **Recent Lab Results**: Quick view of latest test results
- **Active Prescriptions**: Current medications and dosages

### 💓 Vitals Tab
- **Interactive Charts**: Visualize health trends over time using Recharts
  - Line charts for Blood Pressure (dual lines for systolic/diastolic)
  - Line chart for Heart Rate
  - Bar chart for Blood Sugar levels
  - Line chart for Weight tracking
- **Vitals History Table**: Complete historical records with dates and recording doctors
- **Chart Selector**: Switch between different vital signs dynamically

### 🧪 Lab Results Tab
- **Detailed Test Results**: Comprehensive lab reports with multiple parameters
- **Category Filtering**: Filter by test type (Blood Test, Imaging, Lab Test)
- **Parameter Analysis**: 
  - Test values with units
  - Reference ranges
  - Status indicators (Normal, Borderline, Abnormal)
- **Color-coded Status Badges**: Visual indicators for test results
- **Download & Share Options**: Export and share lab reports

### 💊 Prescriptions Tab
- **Active Prescriptions**: Current medications with full details
  - Medication name and dosage
  - Frequency and duration
  - Purpose/indication
  - Prescribing doctor
- **Past Prescriptions**: Historical medication records
- **Action Buttons**: 
  - Request refills
  - View detailed prescription information

## Sample Data Included

### Vitals Records (5 entries)
- Dates: Jan 2 - Feb 1, 2026
- Complete vital signs for each date
- Multiple recording doctors

### Lab Results (5 tests)
- Complete Blood Count (CBC)
- Lipid Panel
- Thyroid Function Test
- Chest X-Ray
- Urinalysis

### Prescriptions (3 medications)
- 2 Active prescriptions
- 1 Completed prescription

## UI Features

### Design Elements
- **Responsive Layout**: Works on desktop, tablet, and mobile
- **Tab Navigation**: Easy switching between record types
- **Color-coded Status**: Visual health indicators
  - Green: Normal
  - Orange: Borderline
  - Red: Abnormal
- **Interactive Charts**: Hover tooltips and legends
- **Clean Cards**: Organized information display
- **Professional Icons**: Emoji-based visual aids

### Interactions
- Tab switching for different record types
- Dropdown filtering for lab categories
- Chart type selection for vitals
- Hover effects on cards and items
- Download and share functionality (UI ready)

## Technical Implementation

### Dependencies
- **Recharts**: 2.12.0 for data visualization
  - LineChart for trend data
  - BarChart for discrete measurements
  - Responsive containers
  - Tooltips and legends

### Components
- Main component: `/src/pages/MedicalRecords/index.jsx`
- Styling: `/src/pages/MedicalRecords/MedicalRecords.css`
- Route: `/records`

### Data Structure
- Vitals: Blood pressure, heart rate, sugar, temperature, weight
- Lab Results: Multi-parameter tests with status
- Prescriptions: Medication details with status tracking

## Usage

### Navigation
Access via sidebar: **Medical Records** (📄 icon)

### Viewing Records
1. Click on desired tab (Overview, Vitals, Labs, Prescriptions)
2. Use filters to narrow down results
3. View detailed information in cards/tables
4. Interact with charts to see specific data points

### Chart Interaction
- Select vital sign type from dropdown
- Hover over data points for exact values
- View trends over time period

## Future Enhancements (UI Ready)
- Download all records as PDF
- Share records with doctors
- Upload new lab results
- Set medication reminders
- Add notes to appointments
- Graph customization options

## Color Scheme
- Primary: Blue (#2563eb) for headers and actions
- Success: Green (#10b981) for normal status
- Warning: Orange (#f59e0b) for borderline
- Danger: Red (#ef4444) for abnormal
- Neutral: Gray for secondary info

## Accessibility
- Semantic HTML structure
- Clear labels and headings
- High contrast color combinations
- Keyboard navigation support
- Screen reader friendly
