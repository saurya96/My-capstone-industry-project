# Accessibility Testing & Linting Setup

## 🔧 ESLint Configuration for Accessibility

### Installation
```bash
npm install --save-dev eslint-plugin-jsx-a11y
```

### Configuration
Add to your `.eslintrc.json` or `.eslintrc.js`:

```json
{
  "extends": [
    "plugin:jsx-a11y/recommended"
  ],
  "plugins": [
    "jsx-a11y"
  ],
  "rules": {
    "jsx-a11y/accessible-emoji": "warn",
    "jsx-a11y/alt-text": "error",
    "jsx-a11y/anchor-has-content": "error",
    "jsx-a11y/anchor-is-valid": "error",
    "jsx-a11y/aria-activedescendant-has-tabindex": "error",
    "jsx-a11y/aria-props": "error",
    "jsx-a11y/aria-proptypes": "error",
    "jsx-a11y/aria-role": "error",
    "jsx-a11y/aria-unsupported-elements": "error",
    "jsx-a11y/click-events-have-key-events": "error",
    "jsx-a11y/heading-has-content": "error",
    "jsx-a11y/html-has-lang": "error",
    "jsx-a11y/iframe-has-title": "error",
    "jsx-a11y/img-redundant-alt": "error",
    "jsx-a11y/interactive-supports-focus": "error",
    "jsx-a11y/label-has-associated-control": "error",
    "jsx-a11y/media-has-caption": "warn",
    "jsx-a11y/mouse-events-have-key-events": "error",
    "jsx-a11y/no-access-key": "error",
    "jsx-a11y/no-autofocus": "warn",
    "jsx-a11y/no-distracting-elements": "error",
    "jsx-a11y/no-interactive-element-to-noninteractive-role": "error",
    "jsx-a11y/no-noninteractive-element-interactions": "error",
    "jsx-a11y/no-noninteractive-element-to-interactive-role": "error",
    "jsx-a11y/no-noninteractive-tabindex": "error",
    "jsx-a11y/no-redundant-roles": "error",
    "jsx-a11y/no-static-element-interactions": "error",
    "jsx-a11y/role-has-required-aria-props": "error",
    "jsx-a11y/role-supports-aria-props": "error",
    "jsx-a11y/scope": "error",
    "jsx-a11y/tabindex-no-positive": "error"
  }
}
```

## 🧪 Automated Testing with axe-core

### Installation
```bash
npm install --save-dev @axe-core/react
```

### Setup in Development
Add to `src/main.jsx`:

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';

// Accessibility testing in development
if (process.env.NODE_ENV !== 'production') {
  import('@axe-core/react').then((axe) => {
    axe.default(React, ReactDOM, 1000, {
      rules: [
        {
          id: 'color-contrast',
          enabled: true,
        },
      ],
    });
  });
}

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

This will log accessibility issues to the console during development.

## 🔍 Browser Extensions for Testing

### Chrome/Edge
1. **axe DevTools** (Free)
   - https://chrome.google.com/webstore
   - Automated accessibility testing
   - Guided manual tests

2. **WAVE** (Free)
   - https://wave.webaim.org/extension/
   - Visual feedback on page
   - Identifies errors and warnings

3. **Lighthouse** (Built-in)
   - Open DevTools → Lighthouse tab
   - Run accessibility audit
   - Provides score and recommendations

### Firefox
1. **axe DevTools**
   - https://addons.mozilla.org
   - Same as Chrome version

2. **WAVE**
   - Same as Chrome version

## 🎯 Lighthouse CI (Automated Testing)

### Installation
```bash
npm install --save-dev @lhci/cli
```

### Configuration
Create `lighthouserc.js`:

```javascript
module.exports = {
  ci: {
    collect: {
      startServerCommand: 'npm run preview',
      url: ['http://localhost:4173/'],
      numberOfRuns: 3,
    },
    assert: {
      preset: 'lighthouse:recommended',
      assertions: {
        'categories:accessibility': ['error', { minScore: 0.9 }],
        'categories:best-practices': ['error', { minScore: 0.9 }],
        'aria-allowed-attr': 'error',
        'aria-required-attr': 'error',
        'aria-valid-attr': 'error',
        'button-name': 'error',
        'color-contrast': 'warn',
        'duplicate-id-aria': 'error',
        'form-field-multiple-labels': 'error',
        'frame-title': 'error',
        'html-has-lang': 'error',
        'image-alt': 'error',
        'input-image-alt': 'error',
        'label': 'error',
        'link-name': 'error',
        'list': 'error',
        'listitem': 'error',
        'meta-viewport': 'error',
        'tabindex': 'error',
      },
    },
    upload: {
      target: 'temporary-public-storage',
    },
  },
};
```

### Add to package.json
```json
{
  "scripts": {
    "lhci": "lhci autorun"
  }
}
```

### Run
```bash
npm run build
npm run lhci
```

## 🧬 Jest Testing with jest-axe

### Installation
```bash
npm install --save-dev jest-axe @testing-library/react @testing-library/jest-dom
```

### Example Test
```javascript
import { render } from '@testing-library/react';
import { axe, toHaveNoViolations } from 'jest-axe';
import LoginForm from './LoginForm';

expect.extend(toHaveNoViolations);

describe('LoginForm Accessibility', () => {
  it('should not have accessibility violations', async () => {
    const { container } = render(<LoginForm />);
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });

  it('should have proper labels', () => {
    const { getByLabelText } = render(<LoginForm />);
    expect(getByLabelText('Email address')).toBeInTheDocument();
    expect(getByLabelText('Password')).toBeInTheDocument();
  });

  it('should announce errors to screen readers', () => {
    const { getByRole } = render(<LoginForm />);
    // Submit with invalid data
    fireEvent.submit(getByRole('form'));
    
    const alert = getByRole('alert');
    expect(alert).toHaveTextContent('Please fix the errors');
  });
});
```

## 📊 Pa11y for Automated CI Testing

### Installation
```bash
npm install --save-dev pa11y-ci
```

### Configuration
Create `.pa11yci.json`:

```json
{
  "defaults": {
    "standard": "WCAG2AA",
    "runners": ["axe", "htmlcs"],
    "chromeLaunchConfig": {
      "args": ["--no-sandbox"]
    }
  },
  "urls": [
    "http://localhost:4173/",
    "http://localhost:4173/login",
    "http://localhost:4173/dashboard",
    "http://localhost:4173/search",
    "http://localhost:4173/book"
  ]
}
```

### Add to package.json
```json
{
  "scripts": {
    "pa11y": "pa11y-ci"
  }
}
```

## 🎭 Screen Reader Testing Scripts

### Windows (NVDA)
Create `test-nvda.bat`:
```batch
@echo off
echo Starting NVDA screen reader...
echo Testing accessibility of healthcare portal
echo.
echo Instructions:
echo - Press Down Arrow to read next item
echo - Press Up Arrow to read previous item
echo - Press Insert+F7 for elements list
echo.
start "" "C:\Program Files (x86)\NVDA\nvda.exe"
npm run dev
```

### Mac (VoiceOver)
Create `test-voiceover.sh`:
```bash
#!/bin/bash
echo "Starting VoiceOver..."
echo "Press Cmd+F5 to start/stop VoiceOver"
echo "Press Ctrl+Option+Right Arrow to read next"
echo ""
osascript -e 'tell application "VoiceOver" to activate'
npm run dev
```

## 🔄 GitHub Actions CI

Create `.github/workflows/accessibility.yml`:

```yaml
name: Accessibility Tests

on: [push, pull_request]

jobs:
  accessibility:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - name: Setup Node
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          
      - name: Install dependencies
        run: npm ci
        
      - name: Build project
        run: npm run build
        
      - name: Run Lighthouse CI
        run: |
          npm install -g @lhci/cli
          npm run preview &
          sleep 5
          lhci autorun
          
      - name: Run Pa11y
        run: |
          npm run preview &
          sleep 5
          npm run pa11y
```

## 📈 Accessibility Reporting

### Generate HTML Report
```bash
npm install --save-dev pa11y-ci-reporter-html

# Run with HTML output
pa11y-ci --reporter html > a11y-report.html
```

### View Report
Open `a11y-report.html` in browser to see:
- Issues by severity
- WCAG criteria violated
- Recommendations
- Code snippets

## 🎯 Testing Checklist

### Automated Tests (Run in CI)
- [ ] ESLint jsx-a11y rules
- [ ] axe-core React integration
- [ ] Lighthouse accessibility audit
- [ ] Pa11y CI tests
- [ ] Jest with jest-axe

### Manual Tests (Before Release)
- [ ] Keyboard navigation (Tab, Enter, Escape)
- [ ] Screen reader (NVDA/VoiceOver)
- [ ] Focus indicators visible
- [ ] Color contrast (DevTools)
- [ ] Zoom to 200%
- [ ] High contrast mode
- [ ] Reduced motion respected

### Browser Testing
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile Safari (iOS)
- [ ] Chrome Mobile (Android)

## 🚀 Quick Commands

```bash
# Lint accessibility
npm run lint

# Test with axe-core (dev mode)
npm run dev
# Open console - axe will report issues

# Run Lighthouse
npm run build
npm run preview
# Open DevTools → Lighthouse → Run audit

# Run Pa11y
npm run build
npm run preview &
npm run pa11y

# Run all tests
npm test
```

## 📚 Resources

### Tools
- [axe DevTools](https://www.deque.com/axe/devtools/)
- [WAVE](https://wave.webaim.org/)
- [Lighthouse](https://developers.google.com/web/tools/lighthouse)
- [Pa11y](https://pa11y.org/)

### Guidelines
- [WCAG 2.1](https://www.w3.org/WAI/WCAG21/quickref/)
- [ARIA Practices](https://www.w3.org/WAI/ARIA/apg/)
- [WebAIM](https://webaim.org/)

### Screen Readers
- [NVDA](https://www.nvaccess.org/) (Free, Windows)
- [JAWS](https://www.freedomscientific.com/products/software/jaws/) (Paid, Windows)
- VoiceOver (Built-in, Mac/iOS)
- TalkBack (Built-in, Android)

---

**Start with automated testing, but always validate with manual keyboard and screen reader testing!**
