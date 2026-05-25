# Engine UI Agent Guidelines

## Storybook Mock Data

**Always use static, deterministic mock data in Storybook stories.**

Chromatic runs visual regression tests by taking screenshots of Storybook components. When mock data changes between renders (e.g., random dates, generated names, faker library output), Chromatic flags these as UI changes even though the component itself hasn't changed.

### Do

- Use hardcoded strings, numbers, and dates
- Define mock data in separate `__mocks__.ts` files with fixed values
- Use consistent, predictable test data

```typescript
// Good - static mock data
const mockData = {
  title: "Harvest Event",
  date: "2024-01-15T10:00:00Z",
  quantity: 100,
  options: [
    { label: "Option A", value: "a" },
    { label: "Option B", value: "b" },
  ],
};
```

### Don't

- Use `Math.random()`, `Date.now()`, or `new Date()` without a fixed value
- Use faker or other random data generators
- Generate UUIDs or random IDs dynamically

```typescript
// Bad - random data causes Chromatic false positives
const mockData = {
  title: faker.commerce.productName(),
  date: new Date().toISOString(),
  id: crypto.randomUUID(),
};
```
