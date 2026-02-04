# Quick Test Reference

## 🚀 Run Tests

```bash
npm test              # Run all tests
npm run test:watch    # Watch mode
npm run test:ui       # Visual UI
npm run test:coverage # Coverage report
```

## 📁 Test Files

```
src/
├── __tests__/
│   ├── ProtectedRoute.test.jsx         # 17 tests
│   ├── DoctorSearch.test.jsx           # 22 tests
│   ├── BookingFormNavigation.test.jsx  # 28 tests
│   └── AppointmentsList.test.jsx       # 25 tests
├── test-utils/
│   ├── test-utils.jsx       # Custom render + mocks
│   └── mocks/
│       ├── handlers.js      # MSW API handlers
│       └── server.js        # MSW server
└── setupTests.js            # Test environment
```

## 🧪 Test Template

```javascript
import { screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { renderWithProviders, mockUser } from '@test-utils/test-utils';
import { server } from '@test-utils/mocks/server';
import MyComponent from '@pages/MyComponent';

describe('MyComponent', () => {
  beforeAll(() => server.listen());
  afterEach(() => server.resetHandlers());
  afterAll(() => server.close());

  it('should render correctly', async () => {
    renderWithProviders(<MyComponent />, { user: mockUser });

    await waitFor(() => {
      expect(screen.getByText(/expected/i)).toBeInTheDocument();
    });
  });

  it('should handle user interaction', async () => {
    const user = userEvent.setup();
    renderWithProviders(<MyComponent />, { user: mockUser });

    const button = screen.getByRole('button', { name: /click/i });
    await user.click(button);

    await waitFor(() => {
      expect(screen.getByText(/result/i)).toBeInTheDocument();
    });
  });
});
```

## 🔍 Query Methods

```javascript
// By Role (Best)
screen.getByRole('button', { name: /submit/i })
screen.getByRole('textbox', { name: /email/i })

// By Label
screen.getByLabelText(/email address/i)

// By Text
screen.getByText(/welcome back/i)

// By Placeholder
screen.getByPlaceholderText(/search/i)

// Multiple Elements
screen.getAllByRole('button')

// Query (returns null if not found)
screen.queryByText(/optional/i)

// Find (async, waits)
await screen.findByText(/async content/i)
```

## 🎭 User Events

```javascript
const user = userEvent.setup();

// Click
await user.click(button);

// Type
await user.type(input, 'Hello');

// Clear
await user.clear(input);

// Select
await user.selectOptions(select, 'option1');

// Keyboard
await user.keyboard('{Enter}');
await user.tab();
```

## 🧰 Custom Utilities

```javascript
// Render with providers
renderWithProviders(<Component />, {
  user: mockUser,    // Authenticated user
  route: '/dashboard' // Initial route
});

// Mock data
import { mockUser, mockDoctor, mockAppointment } from '@test-utils/test-utils';

// Override API handler
import { http, HttpResponse } from 'msw';
server.use(
  http.get('/api/doctors', () => {
    return HttpResponse.json([customDoctor]);
  })
);
```

## ✅ Common Patterns

### Test Form Submission
```javascript
it('should submit form', async () => {
  const user = userEvent.setup();
  renderWithProviders(<Form />, { user: mockUser });

  await user.type(screen.getByLabelText(/name/i), 'John');
  await user.type(screen.getByLabelText(/email/i), 'john@example.com');
  await user.click(screen.getByRole('button', { name: /submit/i }));

  await waitFor(() => {
    expect(screen.getByText(/success/i)).toBeInTheDocument();
  });
});
```

### Test Navigation
```javascript
it('should navigate to page', async () => {
  const user = userEvent.setup();
  renderWithProviders(<App />, { user: mockUser, route: '/' });

  await user.click(screen.getByRole('link', { name: /dashboard/i }));

  await waitFor(() => {
    expect(window.location.pathname).toBe('/dashboard');
  });
});
```

### Test Loading State
```javascript
it('should show loading', async () => {
  server.use(
    http.get('/api/data', async () => {
      await new Promise(resolve => setTimeout(resolve, 100));
      return HttpResponse.json(data);
    })
  );

  renderWithProviders(<Component />, { user: mockUser });

  expect(screen.getByText(/loading/i)).toBeInTheDocument();

  await waitFor(() => {
    expect(screen.queryByText(/loading/i)).not.toBeInTheDocument();
  });
});
```

### Test Error State
```javascript
it('should show error', async () => {
  server.use(
    http.get('/api/data', () => {
      return HttpResponse.json(
        { error: 'Failed' },
        { status: 500 }
      );
    })
  );

  renderWithProviders(<Component />, { user: mockUser });

  await waitFor(() => {
    expect(screen.getByText(/error/i)).toBeInTheDocument();
  });
});
```

### Test Protected Routes
```javascript
it('should redirect unauthenticated users', async () => {
  renderWithProviders(<ProtectedRoute />, { route: '/dashboard' });

  await waitFor(() => {
    expect(window.location.pathname).toBe('/login');
  });
});

it('should allow authenticated users', async () => {
  renderWithProviders(<ProtectedRoute />, { 
    user: mockUser,
    route: '/dashboard' 
  });

  await waitFor(() => {
    expect(screen.getByText(/dashboard/i)).toBeInTheDocument();
  });
});
```

## 🐛 Debugging

```javascript
// Print DOM
screen.debug();

// Print element
screen.debug(screen.getByRole('button'));

// Use Vitest UI
npm run test:ui

// Log queries
screen.logTestingPlaygroundURL();
```

## 📊 Coverage

```bash
npm run test:coverage

# View HTML report
open coverage/index.html
```

## ⚡ Tips

1. **Always wait**: Use `waitFor` for async operations
2. **Query by role**: Most accessible method
3. **User events**: Use `userEvent` not `fireEvent`
4. **Cleanup**: MSW server reset in `afterEach`
5. **Specific queries**: Avoid `getByTestId`
6. **Meaningful names**: Describe expected behavior
7. **Test behavior**: Not implementation

## 🎯 Test Coverage

- ✅ Protected Routes: 17 tests
- ✅ Doctor Search: 22 tests
- ✅ Booking Form: 28 tests
- ✅ Appointments: 25 tests

**Total: 92 tests**

For complete guide, see [TESTING_GUIDE.md](TESTING_GUIDE.md)
