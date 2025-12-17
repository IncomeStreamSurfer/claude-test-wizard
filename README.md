# Test Wizard - Claude Code Plugin

Automated test generation and coverage optimization for Claude Code.

## Overview

Test Wizard transforms Claude into a test generation specialist that can create comprehensive unit tests, integration tests, and end-to-end tests for any codebase. It helps you achieve high test coverage, implement test-driven development, and establish testing best practices.

## Features

- **Unit Test Generation**: Create tests for functions, classes, and modules
- **Integration Testing**: Test component interactions and API integrations
- **E2E Test Generation**: Create user flow and workflow tests
- **Multiple Frameworks**: Support for Jest, Vitest, PyTest, JUnit, RSpec, and more
- **TDD Support**: Implement test-driven development workflows
- **Coverage Optimization**: Identify untested code and generate missing tests
- **Mock Generation**: Create mocks for dependencies and external services
- **Test Refactoring**: Improve existing test suites
- **Best Practices**: Apply AAA pattern, proper assertions, and test organization

## Installation

### As a Claude Code Plugin

1. Clone this repository to your Claude plugins directory:
   ```bash
   git clone https://github.com/IncomeStreamSurfer/claude-test-wizard.git ~/.claude/plugins/test-wizard
   ```

2. The plugin will be automatically detected by Claude Code.

### As a Standalone Skill

Copy the `skills/test-wizard/SKILL.md` file to your project's `.claude/skills/` directory.

## Usage

Activate the Test Wizard skill when writing tests:

```
Use the test-wizard skill to generate unit tests for my UserService class
```

Or let Claude automatically detect testing needs:

```
I need comprehensive tests for this React component with 80%+ coverage
```

## Example Workflows

### Generate Unit Tests

```
Generate comprehensive Jest tests for this TypeScript class with all edge cases
```

Test Wizard will:
1. Analyze the class methods and dependencies
2. Create test file with proper structure
3. Generate mocks for dependencies
4. Write tests for happy path scenarios
5. Add error case testing
6. Include edge cases and boundary conditions
7. Achieve 80%+ code coverage

### Create React Component Tests

```
Generate React Testing Library tests for this component
```

Test Wizard will:
1. Set up proper test environment
2. Mock hooks and context providers
3. Test all user interactions
4. Validate loading and error states
5. Test accessibility features
6. Verify component lifecycle
7. Include snapshot tests if appropriate

### Implement TDD Workflow

```
Help me write tests first for a new payment processing feature
```

Test Wizard will:
1. Discuss requirements and edge cases
2. Write failing tests (Red phase)
3. Guide minimal implementation (Green phase)
4. Suggest refactoring improvements
5. Ensure tests remain passing
6. Achieve comprehensive coverage

### Optimize Test Coverage

```
My test coverage is at 60%. Help me get to 85%+
```

Test Wizard will:
1. Analyze coverage report
2. Identify untested code paths
3. Generate missing test cases
4. Focus on critical paths first
5. Add boundary and error tests
6. Remove redundant tests
7. Verify new coverage metrics

### Generate E2E Tests

```
Create Playwright tests for the user registration flow
```

Test Wizard will:
1. Map out user flow steps
2. Create page object models
3. Write scenario-based tests
4. Include success and error paths
5. Add visual regression tests
6. Test across different viewports
7. Include accessibility checks

## Best Practices

Test Wizard teaches and implements:

- **AAA Pattern**: Arrange, Act, Assert structure
- **Test Independence**: Each test runs independently
- **Descriptive Names**: Clear, behavior-focused test names
- **Single Responsibility**: One behavior per test
- **Proper Mocking**: Mock external dependencies, not internals
- **Coverage Goals**: 80%+ overall, 100% for critical paths
- **Fast Tests**: Keep unit tests under 1ms each

## Supported Frameworks

### JavaScript/TypeScript
- Jest
- Vitest
- Mocha
- Jasmine
- React Testing Library
- Vue Test Utils
- Playwright
- Cypress

### Python
- PyTest
- unittest
- nose2
- Robot Framework

### Java
- JUnit 5
- TestNG
- Mockito
- AssertJ

### Ruby
- RSpec
- Minitest
- Capybara

### Go
- testing package
- testify
- gomock

### C# / .NET
- NUnit
- xUnit
- MSTest
- Moq

### PHP
- PHPUnit
- Pest
- Mockery

## Common Use Cases

### Legacy Code Testing

Add tests to existing code:
- Characterization tests
- Integration tests first
- Gradual refactoring
- Incremental coverage improvement

### Refactoring Support

Maintain test coverage during refactoring:
- Write tests before refactoring
- Keep tests passing
- Refactor tests with code
- Verify behavior preservation

### Bug Regression Prevention

Create tests for bugs:
- Write failing test reproducing bug
- Fix the bug
- Ensure test passes
- Prevent future regressions

### API Contract Testing

Test API contracts:
- Request/response validation
- Schema compliance
- Error handling
- Version compatibility

## Testing Strategies

### Unit Testing

Focus on individual functions and methods:
- Test pure functions
- Mock dependencies
- Test edge cases
- Validate error handling

### Integration Testing

Test component interactions:
- Database operations
- API integrations
- Service communication
- Event handling

### End-to-End Testing

Test complete user flows:
- User journeys
- Business processes
- Cross-browser testing
- Mobile responsiveness

### Performance Testing

Test application performance:
- Response time assertions
- Load testing
- Memory leak detection
- Rendering performance

## Test Organization

### File Structure

```
src/
  components/
    UserProfile.tsx
    UserProfile.test.tsx
  services/
    userService.ts
    userService.test.ts
  __tests__/
    integration/
      userFlow.test.ts
    e2e/
      auth.spec.ts
```

### Test Naming

```javascript
describe('UserService', () => {
  describe('getUserById', () => {
    it('should return user when ID exists', () => {});
    it('should return null when ID does not exist', () => {});
    it('should throw error for invalid ID format', () => {});
  });
});
```

## Coverage Reports

### Generate Coverage

```bash
# Jest
npm test -- --coverage

# Vitest
npm test -- --coverage

# PyTest
pytest --cov=src --cov-report=html

# Go
go test -cover ./...
```

### Coverage Thresholds

```javascript
// jest.config.js
module.exports = {
  coverageThresholds: {
    global: {
      statements: 80,
      branches: 75,
      functions: 80,
      lines: 80
    }
  }
};
```

## Advanced Features

### Snapshot Testing

Test component output:

```javascript
test('renders correctly', () => {
  const tree = renderer.create(<UserProfile userId="123" />).toJSON();
  expect(tree).toMatchSnapshot();
});
```

### Mutation Testing

Verify test effectiveness:

```bash
# Stryker for JavaScript
npx stryker run

# mutmut for Python
mutmut run
```

### Visual Regression Testing

Test visual changes:

```javascript
test('visual regression', async ({ page }) => {
  await page.goto('/profile');
  await expect(page).toHaveScreenshot();
});
```

### Property-Based Testing

Test with generated inputs:

```javascript
import fc from 'fast-check';

test('addition is commutative', () => {
  fc.assert(
    fc.property(fc.integer(), fc.integer(), (a, b) => {
      return add(a, b) === add(b, a);
    })
  );
});
```

## CI/CD Integration

### GitHub Actions

```yaml
name: Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
      - run: npm ci
      - run: npm test -- --coverage
      - uses: codecov/codecov-action@v3
```

### Pre-commit Hooks

```json
{
  "husky": {
    "hooks": {
      "pre-commit": "npm test",
      "pre-push": "npm test -- --coverage"
    }
  }
}
```

## Troubleshooting

Test Wizard can help debug:

- Failing tests
- Flaky tests
- Slow test suites
- Mock configuration issues
- Coverage gaps
- Test maintenance problems

## Performance Tips

1. **Parallelize Tests**: Run tests concurrently
2. **Use Test.skip**: Temporarily skip slow tests
3. **Mock Heavy Operations**: Avoid real DB/API calls
4. **Optimize Setup**: Share expensive setup across tests
5. **Clear State**: Clean up after each test
6. **Watch Mode**: Use watch for development

## Best Practices Summary

1. Write tests before or with code (TDD/BDD)
2. Keep tests simple and focused
3. Use descriptive test names
4. Mock external dependencies
5. Aim for 80%+ coverage
6. Test behavior, not implementation
7. Keep tests fast and independent
8. Review tests in code reviews
9. Update tests with code changes
10. Delete obsolete tests

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

MIT License - see LICENSE file for details

## Author

Created by IncomeStreamSurfer

## Support

For issues or questions:
- Open an issue on GitHub
- Consult the SKILL.md documentation
- Ask Claude with the test-wizard skill activated

---

**Note**: Test Wizard works with any testing framework and language. It helps you write better tests faster and achieve comprehensive coverage.
