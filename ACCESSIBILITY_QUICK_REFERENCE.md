# Accessibility Quick Reference Card

## 🎯 Essential ARIA Attributes

### Form Inputs
```jsx
<input
  id="email"
  aria-label="Email address"           // Descriptive label
  aria-required="true"                  // Required field
  aria-invalid={hasError}               // Validation state
  aria-describedby="email-error"        // Link to error message
  autoComplete="email"                  // Browser autocomplete
/>
{hasError && (
  <span id="email-error" role="alert" aria-live="assertive">
    {error}
  </span>
)}
```

### Buttons
```jsx
<button
  aria-label="Submit form"              // Descriptive label
  aria-busy={isLoading}                 // Loading state
  disabled={isLoading}                  // Disable when busy
>
  {isLoading ? 'Submitting...' : 'Submit'}
</button>
```

### Select/Dropdown
```jsx
<select
  id="specialty"
  aria-label="Filter by specialty"      // Descriptive label
  aria-required="true"                  // If required
>
  <option value="">All Specialties</option>
  <option value="cardiology">Cardiology</option>
</select>
```

### Toggle Button
```jsx
<button
  aria-pressed={isPressed}              // Toggle state
  aria-label="Toggle filters"
>
  Filters
</button>
```

### Expandable Section
```jsx
<button
  aria-expanded={isOpen}                // Expanded state
  aria-controls="filter-panel"          // Controls this ID
>
  Show Filters
</button>
<div id="filter-panel" hidden={!isOpen}>
  {/* Filter content */}
</div>
```

### Radio Group
```jsx
<div role="radiogroup" aria-labelledby="time-label" aria-required="true">
  <label id="time-label">Select Time</label>
  <button role="radio" aria-checked={selected}>9:00 AM</button>
  <button role="radio" aria-checked={!selected}>10:00 AM</button>
</div>
```

### Progress Bar
```jsx
<div
  role="progressbar"
  aria-label="Form completion progress"
  aria-valuenow={currentStep}
  aria-valuemin="1"
  aria-valuemax="4"
  aria-valuetext={`Step ${currentStep} of 4`}
>
  <div style={{ width: `${progress}%` }} />
</div>
```

### Dialog/Modal
```jsx
<div
  role="dialog"
  aria-modal="true"
  aria-labelledby="dialog-title"
  aria-describedby="dialog-desc"
>
  <h2 id="dialog-title">Confirm Action</h2>
  <p id="dialog-desc">Are you sure?</p>
  <button onClick={onClose} aria-label="Close dialog">Close</button>
</div>
```

### Region/Section
```jsx
<div role="region" aria-label="Search results">
  {/* Content */}
</div>
```

### Alert/Status
```jsx
// Error - interrupts
<div role="alert" aria-live="assertive">
  Error: Please fix the form
</div>

// Info - doesn't interrupt
<div role="status" aria-live="polite">
  Loading complete
</div>
```

## 🎹 Keyboard Navigation

| Key | Action |
|-----|--------|
| `Tab` | Move to next focusable element |
| `Shift + Tab` | Move to previous focusable element |
| `Enter` | Activate button/link |
| `Space` | Activate button, toggle checkbox |
| `Arrow Keys` | Navigate within components (radio, dropdown) |
| `Escape` | Close modal/dialog |
| `Home` | Jump to first item |
| `End` | Jump to last item |

## 🎨 Focus Styles (Already in CSS)

```css
/* All interactive elements */
*:focus-visible {
  outline: 3px solid var(--focus-color);
  outline-offset: 2px;
}

/* Buttons get extra shadow */
button:focus-visible {
  outline: 3px solid var(--focus-color);
  box-shadow: 0 0 0 4px rgba(255, 165, 0, 0.2);
}
```

## 🔊 Screen Reader Announcements

### Using the Hook
```jsx
import { useAnnouncer } from '@hooks/useA11y';

function MyComponent() {
  const announce = useAnnouncer();
  
  const handleAction = () => {
    // Do something
    announce('Action completed', 'polite');      // Non-interrupting
    announce('Error occurred', 'assertive');     // Interrupts
  };
}
```

### Using the Helper
```jsx
import { announce } from '@utils/a11yHelpers';

announce('Data loaded', 'polite');
announce('Critical error', 'assertive');
```

## 🎭 Screen Reader Only Content

```jsx
// Visually hidden but read by screen readers
<span className="sr-only">Additional context</span>

// Hide decorative content from screen readers
<span aria-hidden="true">🔍</span>
```

## 🧩 Common Patterns

### Error Message
```jsx
const [error, setError] = useState('');
const [touched, setTouched] = useState(false);

<input
  aria-invalid={touched && error ? 'true' : 'false'}
  aria-describedby={touched && error ? 'field-error' : undefined}
  onBlur={() => setTouched(true)}
/>
{touched && error && (
  <span id="field-error" className="error-text" role="alert" aria-live="assertive">
    {error}
  </span>
)}
```

### Loading State
```jsx
<button disabled={isLoading} aria-busy={isLoading}>
  {isLoading ? (
    <>
      <span className="spinner" aria-hidden="true" />
      <span>Loading...</span>
    </>
  ) : (
    'Submit'
  )}
</button>
```

### List with Icon
```jsx
<div role="list">
  {items.map(item => (
    <div key={item.id} role="listitem">
      <span aria-hidden="true">⭐</span>
      <span className="sr-only">Rating:</span>
      {item.rating}
    </div>
  ))}
</div>
```

### Required Field Indicator
```jsx
<label htmlFor="email">
  Email Address 
  <span aria-hidden="true">*</span>
  <span className="sr-only">(required)</span>
</label>
<input
  id="email"
  aria-required="true"
/>
```

## 🧪 Testing Checklist

### Keyboard Test
- [ ] Tab through all elements
- [ ] Focus is always visible
- [ ] Enter/Space activates buttons
- [ ] Escape closes modals
- [ ] Skip link works

### Screen Reader Test (NVDA/VoiceOver)
- [ ] All images have alt text
- [ ] All form fields have labels
- [ ] Errors are announced
- [ ] Dynamic changes announced
- [ ] Button purposes are clear

### Visual Test
- [ ] Focus indicators visible
- [ ] Color contrast 4.5:1+
- [ ] Works at 200% zoom
- [ ] Readable in high contrast

## 🚀 Import Shortcuts

```jsx
// Hooks
import { 
  useFocusOnMount, 
  useFocusTrap, 
  useAnnouncer 
} from '@hooks/useA11y';

// Helpers
import { 
  announce, 
  getErrorProps,
  KEYS 
} from '@utils/a11yHelpers';

// Components
import SkipLink from '@components/common/SkipLink';
```

## 📋 autoComplete Values

| Field | Value |
|-------|-------|
| Name | `name` |
| Email | `email` |
| Phone | `tel` |
| Birthday | `bday` |
| Address | `street-address` |
| City | `address-level2` |
| State | `address-level1` |
| Zip | `postal-code` |
| Country | `country` |
| New Password | `new-password` |
| Current Password | `current-password` |

## ⚠️ Common Mistakes to Avoid

❌ `<div onClick={...}>` → ✅ `<button onClick={...}>`
❌ Missing labels → ✅ All inputs have labels
❌ `outline: none` → ✅ Visible focus indicators
❌ Color only → ✅ Color + icon/text
❌ `tabindex="1"` → ✅ `tabindex="0"` or `-1` only
❌ Generic labels → ✅ Descriptive labels
❌ No error association → ✅ `aria-describedby`
❌ Silent updates → ✅ `aria-live` announcements

## 🎯 Priority Order

1. **Semantic HTML** - Use correct elements
2. **Keyboard Access** - Tab to everything
3. **Focus Visible** - Always show focus
4. **Labels** - Label all inputs
5. **ARIA** - Add where HTML isn't enough
6. **Announce** - Tell users about changes
7. **Test** - With keyboard and screen reader

## 📚 Resources

- **Full Guide**: See `ACCESSIBILITY_GUIDE.md`
- **Hooks**: `src/hooks/useA11y.js`
- **Helpers**: `src/utils/a11yHelpers.js`
- **Styles**: `src/styles/index.css`

---

**Remember:** Test with keyboard first, then screen reader, then automated tools!
