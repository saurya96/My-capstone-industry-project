# Accessibility Implementation Guide

## ✅ Accessibility Features Implemented

### 1. **ARIA Labels & Attributes**

All forms now include comprehensive ARIA labels for screen reader support:

#### Login Form
```jsx
<form aria-label="Login form" noValidate>
  <input 
    id="email"
    aria-label="Email address"
    aria-required="true"
    autoComplete="email"
  />
  <input 
    id="password"
    aria-label="Password"
    aria-required="true"
    autoComplete="current-password"
  />
  <div className="error-message" role="alert" aria-live="polite">
    {error}
  </div>
</form>
```

#### Register Form
- Password requirements communicated via `aria-describedby`
- All fields have proper `aria-label` and `autoComplete` attributes
- Hidden helper text for screen readers using `sr-only` class

#### Search Form
```jsx
<input 
  aria-label="Search doctors by name, specialty, or hospital"
  autoComplete="off"
/>
<button 
  aria-expanded={showFilters}
  aria-controls="advanced-filters"
>
  Filters
</button>
<div id="advanced-filters" role="region" aria-label="Advanced search filters">
  {/* Filter controls */}
</div>
```

### 2. **Multi-Step Form Accessibility (BookAppointment)**

#### Progress Indicator
```jsx
<div role="navigation" aria-label="Appointment booking progress">
  <div 
    role="progressbar"
    aria-label="Form completion progress"
    aria-valuenow={currentStep}
    aria-valuemin="1"
    aria-valuemax="4"
    aria-valuetext={`Step ${currentStep} of 4`}
  />
</div>
```

#### Step Content
Each step is a semantic region:
```jsx
<div 
  ref={stepRefs[currentStep]} 
  tabIndex="-1"
  role="region" 
  aria-label={`Step ${currentStep}: ${stepTitle}`}
>
  <h2 id="step-title">{stepTitle}</h2>
  {/* Step content */}
</div>
```

#### Focus Management
- Focus automatically moves to step content on navigation
- Error announcements with `aria-live="assertive"`
- Success feedback with `aria-live="polite"`

#### Time Slot Selection
```jsx
<div role="radiogroup" aria-labelledby="time-slots-label" aria-required="true">
  {timeSlots.map((slot) => (
    <button
      role="radio"
      aria-checked={formData.time === slot}
      aria-label={`${slot} time slot`}
    />
  ))}
</div>
```

#### Doctor Selection
```jsx
<div role="list" aria-label="Available doctors">
  <button
    role="listitem"
    aria-label={`Select ${doctor.name}, ${doctor.specialty}, 
                 rated ${doctor.rating} stars, 
                 consultation fee $${doctor.consultationFee}
                 ${doctor.availableToday ? ', available today' : ''}`}
  />
</div>
```

#### Navigation Buttons
```jsx
<div role="group" aria-label="Form navigation">
  <button 
    aria-label="Go to previous step"
    aria-disabled={currentStep === 1}
  >
    Previous
  </button>
  
  <div aria-live="polite" aria-atomic="true">
    Step {currentStep} of 4
  </div>
  
  <button 
    aria-label="Go to next step"
    aria-busy={isSubmitting}
  >
    Next
  </button>
</div>
```

### 3. **Keyboard Navigation**

#### Focus Indicators (Global CSS)
```css
/* High contrast focus outlines */
*:focus-visible {
  outline: 3px solid var(--focus-color);
  outline-offset: 2px;
}

/* Enhanced form focus */
input:focus-visible,
textarea:focus-visible,
select:focus-visible {
  outline: 3px solid var(--focus-color);
  border-color: var(--focus-color);
}

/* Button focus with shadow */
button:focus-visible {
  outline: 3px solid var(--focus-color);
  box-shadow: 0 0 0 4px rgba(255, 165, 0, 0.2);
}
```

#### Skip Links
```jsx
import SkipLink from '@components/common/SkipLink';

<SkipLink targetId="main-content">
  Skip to main content
</SkipLink>

<main id="main-content" tabIndex="-1">
  {/* Main content */}
</main>
```

#### Custom Hooks for Keyboard Navigation

**useFocusOnMount**
```javascript
import { useFocusOnMount } from '@hooks/useA11y';

const MyComponent = () => {
  const focusRef = useFocusOnMount();
  
  return <div ref={focusRef} tabIndex="-1">
    {/* Content */}
  </div>;
};
```

**useFocusTrap** (for modals)
```javascript
import { useFocusTrap } from '@hooks/useA11y';

const Modal = ({ isOpen, onClose }) => {
  const trapRef = useFocusTrap(isOpen);
  
  return isOpen ? (
    <div ref={trapRef} role="dialog" aria-modal="true">
      {/* Modal content */}
    </div>
  ) : null;
};
```

**useKeyboardNavigation** (for lists)
```javascript
import { useKeyboardNavigation } from '@hooks/useA11y';

const ListComponent = ({ items, onSelect }) => {
  const { itemRefs, handleKeyDown } = useKeyboardNavigation(items, onSelect);
  
  return (
    <div onKeyDown={handleKeyDown}>
      {items.map((item, index) => (
        <div 
          key={item.id}
          ref={el => itemRefs.current[index] = el}
          tabIndex="0"
        >
          {item.name}
        </div>
      ))}
    </div>
  );
};
```

### 4. **Screen Reader Announcements**

#### Live Region Hook
```javascript
import { useAnnouncer } from '@hooks/useA11y';

const MyComponent = () => {
  const announce = useAnnouncer();
  
  const handleAction = () => {
    // Do something
    announce('Action completed successfully', 'polite');
    // or
    announce('Error occurred', 'assertive');
  };
};
```

#### Helper Function
```javascript
import { announce } from '@utils/a11yHelpers';

// Polite announcement (non-interrupting)
announce('Loading complete', 'polite');

// Assertive announcement (interrupts current speech)
announce('Error: Please fix the form', 'assertive');
```

### 5. **Form Validation & Error Handling**

#### Error Props Helper
```javascript
import { getErrorProps } from '@utils/a11yHelpers';

const { touched, errors } = useFormState();

<input
  {...getErrorProps('email', errors.email, touched.email)}
  // Returns: {
  //   'aria-invalid': 'true',
  //   'aria-describedby': 'email-error',
  //   className: 'input-error'
  // }
/>
{touched.email && errors.email && (
  <span id="email-error" role="alert" aria-live="assertive">
    {errors.email}
  </span>
)}
```

#### Error Message Styling
```css
.error-text,
.error-message {
  color: var(--error-color);
  display: flex;
  align-items: center;
}

.error-text::before {
  content: '⚠';
  margin-right: 0.25rem;
}
```

### 6. **Visual Accessibility**

#### Color Contrast
- All text meets WCAG AA standards (4.5:1 minimum)
- Focus indicators use high-contrast orange (#ffa500)
- Error states use distinct red color with icons

#### Focus Indicators
- 3px solid outline on all interactive elements
- 2px offset for better visibility
- Additional box shadow on buttons
- Visible skip link on keyboard focus

#### Reduced Motion
```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

#### High Contrast Mode
```css
@media (prefers-contrast: high) {
  :root {
    --focus-outline-width: 4px;
    --border-color: #000000;
  }
  
  button,
  input,
  select,
  textarea {
    border: 2px solid currentColor;
  }
}
```

### 7. **Screen Reader Only Content**

#### SR-Only Class
```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

#### Usage
```jsx
<button>
  <span aria-hidden="true">⭐</span>
  <span className="sr-only">Rating:</span>
  4.5
</button>

// Screen reader hears: "Rating: 4.5"
// Visual users see: "⭐ 4.5"
```

### 8. **Semantic HTML**

All components use proper semantic elements:
- `<main>` for main content
- `<nav>` for navigation
- `<article>` for self-contained content
- `<section>` with `aria-label` for regions
- `<button>` for actions (not `<div>` with click handlers)
- `<a>` for navigation links

## 🎯 WCAG 2.1 Compliance

### Level A (All Implemented)
- ✅ Keyboard accessible
- ✅ Focus visible
- ✅ Text alternatives for non-text content
- ✅ Meaningful sequence
- ✅ Error identification

### Level AA (All Implemented)
- ✅ Color contrast (4.5:1 minimum)
- ✅ Focus order
- ✅ Link purpose in context
- ✅ Multiple ways to navigate
- ✅ Labels and instructions
- ✅ Error suggestions

### Level AAA (Partially Implemented)
- ✅ Enhanced focus indicators
- ✅ Error prevention (confirmation steps)
- ⚠️ Sign language interpretation (not applicable)

## 🚀 Usage Examples

### Example 1: Accessible Form Field
```jsx
import { useState } from 'react';
import { getErrorProps } from '@utils/a11yHelpers';

function FormField({ label, name, type = 'text', required = false }) {
  const [value, setValue] = useState('');
  const [error, setError] = useState('');
  const [touched, setTouched] = useState(false);

  return (
    <div className="form-group">
      <label htmlFor={name}>{label} {required && '*'}</label>
      <input
        id={name}
        name={name}
        type={type}
        value={value}
        onChange={(e) => setValue(e.target.value)}
        onBlur={() => setTouched(true)}
        {...getErrorProps(name, error, touched)}
        aria-required={required}
        autoComplete={getAutoComplete(name)} // email, tel, name, etc.
      />
      {touched && error && (
        <span id={`${name}-error`} className="error-text" role="alert" aria-live="assertive">
          {error}
        </span>
      )}
    </div>
  );
}
```

### Example 2: Accessible Button with Loading State
```jsx
function SubmitButton({ isLoading, onClick, children }) {
  return (
    <button
      type="submit"
      onClick={onClick}
      disabled={isLoading}
      aria-busy={isLoading}
      aria-label={isLoading ? 'Submitting form' : 'Submit form'}
    >
      {isLoading ? (
        <>
          <span className="spinner" aria-hidden="true" />
          <span>Submitting...</span>
        </>
      ) : (
        children
      )}
    </button>
  );
}
```

### Example 3: Accessible Modal Dialog
```jsx
import { useFocusTrap } from '@hooks/useA11y';
import { useEffect } from 'react';

function Modal({ isOpen, onClose, title, children }) {
  const trapRef = useFocusTrap(isOpen);

  useEffect(() => {
    if (isOpen) {
      // Prevent background scroll
      document.body.style.overflow = 'hidden';
      // Announce modal opened
      announce(`${title} dialog opened`, 'polite');
    } else {
      document.body.style.overflow = '';
    }
    
    return () => {
      document.body.style.overflow = '';
    };
  }, [isOpen, title]);

  if (!isOpen) return null;

  return (
    <div className="modal-overlay" onClick={onClose}>
      <div
        ref={trapRef}
        className="modal-content"
        role="dialog"
        aria-modal="true"
        aria-labelledby="modal-title"
        onClick={(e) => e.stopPropagation()}
      >
        <h2 id="modal-title">{title}</h2>
        <div>{children}</div>
        <button
          onClick={onClose}
          aria-label="Close dialog"
        >
          Close
        </button>
      </div>
    </div>
  );
}
```

### Example 4: Accessible Tab Interface
```jsx
function Tabs({ tabs, activeTab, onChange }) {
  return (
    <div className="tabs">
      <div role="tablist" aria-label="Profile sections">
        {tabs.map((tab) => (
          <button
            key={tab.id}
            role="tab"
            aria-selected={activeTab === tab.id}
            aria-controls={`panel-${tab.id}`}
            id={`tab-${tab.id}`}
            onClick={() => onChange(tab.id)}
            tabIndex={activeTab === tab.id ? 0 : -1}
          >
            {tab.label}
          </button>
        ))}
      </div>
      
      {tabs.map((tab) => (
        <div
          key={tab.id}
          role="tabpanel"
          id={`panel-${tab.id}`}
          aria-labelledby={`tab-${tab.id}`}
          hidden={activeTab !== tab.id}
        >
          {tab.content}
        </div>
      ))}
    </div>
  );
}
```

## 🧪 Testing Accessibility

### Automated Testing Tools
```bash
# Install dependencies
npm install --save-dev @axe-core/react eslint-plugin-jsx-a11y

# Add to your test setup
import { axe } from '@axe-core/react';

if (process.env.NODE_ENV !== 'production') {
  axe(React, ReactDOM, 1000);
}
```

### Manual Testing Checklist

#### Keyboard Navigation
- [ ] Tab through all interactive elements
- [ ] Ensure focus is always visible
- [ ] Shift+Tab works in reverse
- [ ] Enter/Space activates buttons
- [ ] Arrow keys work in custom controls (radio groups, dropdowns)
- [ ] Escape closes modals/dialogs
- [ ] Skip links work and are visible on focus

#### Screen Reader Testing
- [ ] Test with NVDA (Windows)
- [ ] Test with JAWS (Windows)
- [ ] Test with VoiceOver (Mac/iOS)
- [ ] Test with TalkBack (Android)
- [ ] All images have alt text
- [ ] All form fields have labels
- [ ] Error messages are announced
- [ ] Dynamic content updates are announced
- [ ] Focus changes are announced

#### Visual Testing
- [ ] Color contrast meets 4.5:1 minimum
- [ ] Focus indicators are visible on all elements
- [ ] Text can be resized to 200% without loss of functionality
- [ ] Page is usable at 400% zoom
- [ ] Works with Windows High Contrast mode
- [ ] Works with Dark mode

#### Form Testing
- [ ] All fields have visible labels
- [ ] Required fields are indicated
- [ ] Error messages are clear and helpful
- [ ] Errors are associated with fields (aria-describedby)
- [ ] Success feedback is provided
- [ ] Form can be completed using only keyboard

### Browser Testing
Test on:
- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile Safari (iOS)
- Chrome Mobile (Android)

### Screen Reader Commands

**NVDA (Windows)**
- Insert + Down Arrow: Read next item
- Insert + Up Arrow: Read previous item
- Insert + F7: Elements list
- Insert + B: Read current line

**VoiceOver (Mac)**
- VO + Right Arrow: Read next item
- VO + Left Arrow: Read previous item
- VO + U: Rotor (elements list)
- VO + A: Read from current position

## 📚 Best Practices

### 1. Always Use Semantic HTML
```jsx
// ❌ Bad
<div onClick={handleClick}>Click me</div>

// ✅ Good
<button onClick={handleClick}>Click me</button>
```

### 2. Provide Text Alternatives
```jsx
// ❌ Bad
<button>🔍</button>

// ✅ Good
<button aria-label="Search">
  <span aria-hidden="true">🔍</span>
</button>
```

### 3. Manage Focus Properly
```jsx
// ❌ Bad - No focus management
const handleDelete = () => {
  deleteItem();
};

// ✅ Good - Return focus to logical location
const handleDelete = () => {
  deleteItem();
  nextFocusElement.current?.focus();
  announce('Item deleted', 'polite');
};
```

### 4. Provide Clear Labels
```jsx
// ❌ Bad
<button>Submit</button>

// ✅ Good
<button aria-label="Submit appointment booking form">
  Submit
</button>
```

### 5. Use Live Regions for Dynamic Content
```jsx
// ❌ Bad - No announcement
setResults(data);

// ✅ Good - Announces to screen readers
setResults(data);
announce(`${data.length} results found`, 'polite');
```

### 6. Handle Loading States
```jsx
// ❌ Bad
{loading ? <div>Loading...</div> : <Content />}

// ✅ Good
{loading ? (
  <div role="status" aria-live="polite" aria-busy="true">
    <span className="spinner" aria-hidden="true" />
    <span>Loading content...</span>
  </div>
) : (
  <Content />
)}
```

### 7. Validate Against Multiple Criteria
```jsx
const validate = (value) => {
  if (!value) return 'This field is required';
  if (value.length < 3) return 'Must be at least 3 characters';
  if (!emailRegex.test(value)) return 'Please enter a valid email';
  return '';
};
```

## 🔧 Utility Files Reference

### Created Files
1. **`src/hooks/useA11y.js`** - Custom accessibility hooks
   - `useFocusOnMount()` - Auto-focus on mount
   - `useFocusTrap()` - Focus trap for modals
   - `useKeyboardNavigation()` - Arrow key navigation
   - `useAnnouncer()` - Screen reader announcements
   - `useSkipLink()` - Skip link functionality
   - `useId()` - Generate unique IDs

2. **`src/utils/a11yHelpers.js`** - Accessibility utility functions
   - `isFocusable()` - Check if element is focusable
   - `getFocusableElements()` - Get all focusable elements
   - `trapFocus()` - Trap focus within container
   - `getErrorProps()` - Generate error ARIA attributes
   - `announce()` - Create announcements
   - `getButtonA11yProps()` - Generate button ARIA attributes
   - `KEYS` - Keyboard key constants
   - `isActionKey()` - Check for Enter/Space
   - `isNavigationKey()` - Check for arrow keys

3. **`src/components/common/SkipLink.jsx`** - Skip to main content link
4. **`src/components/common/SkipLink.css`** - Skip link styles

## 🎓 Additional Resources

- [WCAG 2.1 Guidelines](https://www.w3.org/WAI/WCAG21/quickref/)
- [WAI-ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [MDN Accessibility Guide](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
- [WebAIM Resources](https://webaim.org/)
- [A11y Project Checklist](https://www.a11yproject.com/checklist/)
- [Inclusive Components](https://inclusive-components.design/)

## 🚨 Common Pitfalls to Avoid

1. ❌ Using `tabindex` values other than 0 or -1
2. ❌ Hiding focus indicators with `outline: none` without providing alternatives
3. ❌ Using click handlers on non-interactive elements without keyboard support
4. ❌ Not providing text alternatives for icons
5. ❌ Using color alone to convey information
6. ❌ Automatically moving focus without user interaction
7. ❌ Using `aria-label` on non-interactive elements
8. ❌ Creating custom controls without proper ARIA attributes
9. ❌ Not testing with actual screen readers
10. ❌ Forgetting about mobile screen readers

## ✅ Checklist for New Components

When creating new components:

- [ ] Uses semantic HTML elements
- [ ] All interactive elements are keyboard accessible
- [ ] Focus indicators are visible
- [ ] ARIA labels provided where needed
- [ ] Form fields have associated labels
- [ ] Errors are announced and associated with fields
- [ ] Loading states have proper ARIA attributes
- [ ] Dynamic content changes are announced
- [ ] Color contrast meets WCAG AA standards
- [ ] Works with screen readers
- [ ] Tested with keyboard only
- [ ] Tested at 200% zoom
- [ ] Reduces motion respected
- [ ] High contrast mode supported
