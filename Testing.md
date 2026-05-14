wiki/Testing.md

md
# Testing

## Testing Strategy

M8 Business Suite uses a comprehensive testing approach:

- **Unit Tests** - Individual functions and utilities
- **Component Tests** - React components in isolation
- **Integration Tests** - Multiple components working together
- **E2E Tests** - Full user workflows (future)

## Test Stack

- **Jest** - Test runner and framework
- **React Testing Library** - Component testing
- **@testing-library/user-event** - User interaction simulation

## Running Tests

### Run All Tests

```bash
npm test
Watch Mode
bash
npm test -- --watch
Reruns tests when files change; ideal for development.

Coverage Report
bash
npm test -- --coverage
Shows code coverage percentage by file.

Test Specific File
bash
npm test -- UserProfile.test.tsx
Test by Pattern
bash
npm test -- --testNamePattern="auth"
Writing Tests
Test File Structure
TypeScript
// UserProfile.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import UserProfile from './UserProfile';

describe('UserProfile Component', () => {
  it('should render user name', () => {
    // Arrange
    const mockUser = { id: '1', name: 'John Doe' };

    // Act
    render(<UserProfile user={mockUser} />);

    // Assert
    expect(screen.getByText('John Doe')).toBeInTheDocument();
  });

  it('should handle button click', async () => {
    // Arrange
    const handleClick = jest.fn();
    render(<UserProfile onClick={handleClick} />);
    const button = screen.getByRole('button', { name: /edit/i });

    // Act
    await userEvent.click(button);

    // Assert
    expect(handleClick).toHaveBeenCalledTimes(1);
  });
});
Test Organization
Use describe blocks to organize tests:

TypeScript
describe('UserService', () => {
  describe('getUserById', () => {
    it('should fetch user by ID', async () => {
      // test
    });

    it('should return null if user not found', async () => {
      // test
    });
  });

  describe('createUser', () => {
    it('should create new user', async () => {
      // test
    });
  });
});
Common Testing Patterns
Testing Components with Props
TypeScript
it('should render with props', () => {
  const props = {
    title: 'Test Title',
    onClose: jest.fn(),
  };

  render(<Modal {...props} />);
  expect(screen.getByText('Test Title')).toBeInTheDocument();
});
Testing User Input
TypeScript
it('should update input value', async () => {
  render(<TextField />);
  const input = screen.getByRole('textbox');

  await userEvent.type(input, 'hello');

  expect(input).toHaveValue('hello');
});
Testing Async Operations
TypeScript
it('should fetch and display data', async () => {
  render(<UserList />);

  // Wait for async operation to complete
  const user = await screen.findByText('John Doe');
  expect(user).toBeInTheDocument();
});
Testing Hooks
TypeScript
import { renderHook, act } from '@testing-library/react';
import { useCounter } from './useCounter';

it('should increment counter', () => {
  const { result } = renderHook(() => useCounter());

  act(() => {
    result.current.increment();
  });

  expect(result.current.count).toBe(1);
});
Mocking Functions
TypeScript
it('should call mock function', () => {
  const mockFn = jest.fn().mockReturnValue('mocked');

  const result = mockFn();

  expect(mockFn).toHaveBeenCalled();
  expect(result).toBe('mocked');
});
Mocking Supabase
TypeScript
jest.mock('@/lib/supabase', () => ({
  from: jest.fn(() => ({
    select: jest.fn().mockResolvedValue({
      data: mockTasks,
      error: null
    })
  }))
}));
Test Coverage Goals
Aim for:

80%+ overall coverage
90%+ for critical features (auth, payments)
70%+ for UI components
100% for utilities and helpers
Best Practices
✅ Do
Write descriptive test names
Test user behavior, not implementation
Keep tests independent and isolated
Mock external dependencies
Use semantic queries (getByRole, getByText)
Group related tests with describe
❌ Don't
Test implementation details
Create complex test fixtures
Mock too much (defeats the purpose)
Leave skipped tests (.skip, .only)
Test HTML structure directly
Create circular test dependencies
Testing Async Operations
Mock API Calls
TypeScript
beforeEach(() => {
  jest.clearAllMocks();
});

it('should handle API error', async () => {
  const mockError = new Error('API Error');
  supabase.from().select.mockRejectedValue(mockError);

  render(<UserList />);

  const error = await screen.findByText('Failed to load users');
  expect(error).toBeInTheDocument();
});
Wait for Elements
TypeScript
it('should display loaded data', async () => {
  render(<Dashboard />);

  // Wait for element to appear
  const element = await screen.findByText('Project Name');
  expect(element).toBeInTheDocument();
});
Debugging Tests
Debug Output
TypeScript
import { screen, debug } from '@testing-library/react';

it('should render', () => {
  render(<Component />);
  debug(); // Prints DOM to console
});
Inspect Elements
TypeScript
screen.logTestingPlaygroundURL(); // Opens Testing Playground
Watch Mode Debug
bash
npm test -- --watch --verbose
CI/CD Integration
Tests run automatically on:

Every pull request
Before merging to main
On deployment
Ensure tests pass before merging:

bash
# Before pushing
npm test -- --coverage
npm run lint
Performance Testing
Monitor Test Speed
bash
npm test -- --verbose --listTests
Slow tests:

Increase Jest timeout: jest.setTimeout(10000)
Reduce test scope
Use beforeAll for expensive setup
E2E Testing (Future)
Plan for end-to-end tests with Playwright or Cypress:

TypeScript
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  webServer: 'http://localhost:3000',
});
For more info, see Jest docs and React Testing Library docs.

Code
