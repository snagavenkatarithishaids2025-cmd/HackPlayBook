# Frontend and End-to-End Testing

## 1. Frontend Testing

Frontend testing checks whether the user interface behaves correctly.

It verifies:
- Page rendering.
- Buttons and forms.
- Navigation.
- Input validation.
- Responsive layouts.
- Error messages.
- API response handling.

## 2. Types of Frontend Testing

### Component Testing

Tests individual UI components.

Example: Testing whether a login button behaves correctly.

### Visual Testing

Checks whether the interface appears as expected.

### Accessibility Testing

Checks whether people can use the application with different accessibility needs.

### Cross-Browser Testing

Checks application behaviour across supported browsers.

### Responsive Testing

Checks whether the interface works across different screen sizes.

## 3. End-to-End Testing

End-to-end testing verifies a complete user workflow from beginning to end.

Example:

```text
Open Website
     |
     v
Register Account
     |
     v
Login
     |
     v
Open Dashboard
     |
     v
View User Information
```

The test checks whether the complete workflow works correctly.

## 4. Useful Tools

| Tool | Purpose |
|---|---|
| Playwright | Browser automation and E2E testing |
| Cypress | Browser-based application testing |
| Vitest | JavaScript/TypeScript testing |
| Jest | JavaScript testing |
| React Testing Library | Testing React components |
| axe-core | Accessibility checks |

## 5. Example E2E Test Scenarios

For a dashboard:

- Dashboard opens successfully.
- Navigation works.
- Data loads correctly.
- Loading indicators disappear.
- Error messages appear when requests fail.
- Important actions produce the expected result.

## 6. Testing Different Screen Sizes

Test commonly supported:
- Mobile.
- Tablet.
- Laptop.
- Desktop.

Check whether:
- Content overflows.
- Buttons remain usable.
- Text is readable.
- Navigation works.
- Important elements remain visible.

## 7. Best Practices

- Test important user journeys.
- Avoid depending on unstable UI selectors.
- Use realistic test data.
- Test loading and error states.
- Keep automated tests repeatable.
- Avoid relying exclusively on screenshots.

## 8. Core Principle

Test the application from the user's perspective, not only from the developer's perspective.