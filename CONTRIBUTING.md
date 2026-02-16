# Contributing to Acme Product Platform

First off, thank you for considering contributing to Acme Product Platform! It's people like you that make this project great.

---

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Process](#development-process)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Testing Requirements](#testing-requirements)
- [Documentation](#documentation)
- [Community](#community)

---

## 📜 Code of Conduct

### Our Pledge

We pledge to make participation in our project a harassment-free experience for everyone, regardless of age, body size, disability, ethnicity, gender identity, level of experience, nationality, personal appearance, race, religion, or sexual identity.

### Our Standards

**Positive behavior includes**:
- Using welcoming and inclusive language
- Being respectful of differing viewpoints
- Gracefully accepting constructive criticism
- Focusing on what is best for the community
- Showing empathy towards other community members

**Unacceptable behavior includes**:
- Trolling, insulting/derogatory comments, and personal attacks
- Public or private harassment
- Publishing others' private information without permission
- Other conduct which could reasonably be considered inappropriate

### Enforcement

Instances of abusive behavior may be reported to the project team at conduct@acme.com. All complaints will be reviewed and investigated promptly and fairly.

---

## 🚀 Getting Started

### Prerequisites

Before contributing, ensure you have:

1. **Development Environment**:
   - Node.js 20+
   - Docker & Docker Compose
   - Git
   - Your favorite IDE (VS Code recommended)

2. **GitHub Account**:
   - Fork the repository
   - Enable 2FA on your account

3. **Local Setup**:
   ```bash
   git clone https://github.com/YOUR-USERNAME/product-platform.git
   cd product-platform
   npm install
   cp .env.example .env
   docker-compose up -d
   npm run dev
   ```

### First Time Contributors

Look for issues labeled `good first issue` or `help wanted`:
- [Good First Issues](https://github.com/acme/product-platform/labels/good%20first%20issue)
- [Help Wanted](https://github.com/acme/product-platform/labels/help%20wanted)

---

## 💻 Development Process

### 1. Choose an Issue

- Browse [open issues](https://github.com/acme/product-platform/issues)
- Comment on the issue to claim it
- Wait for maintainer approval before starting work

### 2. Create a Branch

We follow **Git Flow** branching model:

```bash
# Update develop branch
git checkout develop
git pull origin develop

# Create feature branch
git checkout -b feature/issue-123-short-description

# For bugs
git checkout -b fix/issue-456-bug-description

# For documentation
git checkout -b docs/update-api-docs
```

**Branch naming convention**:
- `feature/issue-XXX-description` - New features
- `fix/issue-XXX-description` - Bug fixes
- `docs/description` - Documentation updates
- `refactor/description` - Code refactoring
- `test/description` - Test improvements

### 3. Make Changes

Follow our [coding standards](#coding-standards) and write clean, maintainable code.

### 4. Write Tests

All code changes must include tests:
- Unit tests for new functions/methods
- Integration tests for API endpoints
- E2E tests for user flows (if applicable)

### 5. Commit Your Changes

We use [Conventional Commits](https://www.conventionalcommits.org/):

```bash
git add .
git commit -m "feat(products): add product search functionality

- Implement full-text search with Elasticsearch
- Add search filters for category and price
- Include pagination for search results

Closes #123"
```

**Commit message format**:
```
<type>(<scope>): <subject>

[optional body]

[optional footer]
```

**Types**:
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation only
- `style` - Code style changes (formatting, no logic change)
- `refactor` - Code refactoring
- `test` - Adding or updating tests
- `chore` - Maintenance tasks
- `perf` - Performance improvements
- `ci` - CI/CD changes

**Examples**:
```
feat(auth): add OAuth 2.0 support
fix(orders): resolve payment processing race condition
docs(api): update REST API documentation
refactor(database): optimize query performance
test(products): add unit tests for product service
```

### 6. Push Your Branch

```bash
git push origin feature/issue-123-short-description
```

---

## 🔀 Pull Request Process

### Before Creating a PR

✅ **Checklist**:
- [ ] Code follows project style guidelines
- [ ] Self-review of code completed
- [ ] Comments added for complex logic
- [ ] Documentation updated (if applicable)
- [ ] Tests added/updated and passing
- [ ] No new warnings or errors
- [ ] Dependent changes merged
- [ ] Commit messages follow conventions

### Creating the Pull Request

1. **Go to GitHub** and create a Pull Request from your branch to `develop`

2. **Fill out the PR template** completely:
   ```markdown
   ## Description
   Brief description of changes

   ## Type of Change
   - [ ] Bug fix
   - [ ] New feature
   - [ ] Breaking change
   - [ ] Documentation update

   ## Related Issue
   Closes #123

   ## Testing
   - How were changes tested?
   - What tests were added?

   ## Screenshots (if applicable)

   ## Checklist
   - [ ] Code follows style guidelines
   - [ ] Self-reviewed code
   - [ ] Added tests
   - [ ] Tests pass locally
   - [ ] Documentation updated
   ```

3. **Request reviewers** - At least 2 reviewers required for feature PRs

4. **Link the issue** - Reference with "Closes #123" or "Fixes #456"

### Pull Request Guidelines

**Size**:
- Keep PRs small and focused (< 400 lines changed preferred)
- Large PRs should be split into multiple smaller ones
- One feature/fix per PR

**Title**:
- Use conventional commit format: `feat(scope): description`
- Clear and descriptive
- Include issue number if applicable

**Description**:
- Explain WHAT changed and WHY
- Include screenshots for UI changes
- List breaking changes clearly
- Describe testing approach

### Code Review Process

1. **Automated Checks** run first:
   - Linting
   - Type checking
   - Unit tests
   - Integration tests
   - Security scanning
   - Build verification

2. **Peer Review**:
   - 2 approvals required for features
   - 1 approval required for docs/tests
   - Address all review comments
   - Re-request review after changes

3. **Approval**:
   - All checks passing ✅
   - All conversations resolved ✅
   - Approved by required reviewers ✅

4. **Merge**:
   - Squash and merge to develop
   - Delete feature branch
   - Close linked issues

### Review Response Time

- Initial review: Within 24 hours
- Follow-up reviews: Within 12 hours
- Critical fixes: Within 4 hours

---

## 📝 Coding Standards

### TypeScript/JavaScript

**Style Guide**: We follow [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)

```typescript
// ✅ Good
interface Product {
  id: string;
  name: string;
  price: number;
}

export const getProduct = async (id: string): Promise<Product> => {
  const product = await db.products.findById(id);
  if (!product) {
    throw new Error(`Product ${id} not found`);
  }
  return product;
};

// ❌ Bad
export const getProduct = async (id) => {
  const product = await db.products.findById(id);
  return product;
};
```

**Key Rules**:
- Use TypeScript for type safety
- Prefer `const` over `let`, avoid `var`
- Use async/await over callbacks
- Write pure functions when possible
- Avoid deep nesting (max 3 levels)
- Use meaningful variable names
- Add JSDoc comments for public APIs

### File Organization

```
src/
├── components/        # React components
│   ├── Product/
│   │   ├── Product.tsx
│   │   ├── Product.test.tsx
│   │   ├── Product.styles.ts
│   │   └── index.ts
├── hooks/            # Custom React hooks
├── services/         # Business logic
├── utils/            # Utility functions
├── types/            # TypeScript types
└── constants/        # Constants
```

### Naming Conventions

```typescript
// Components: PascalCase
export const ProductCard = () => {};

// Functions: camelCase
export const calculateTotal = () => {};

// Constants: UPPER_SNAKE_CASE
export const MAX_PRODUCTS = 100;

// Types/Interfaces: PascalCase
interface UserProfile {}
type ProductStatus = 'active' | 'inactive';

// Files: kebab-case
product-card.tsx
user-service.ts
```

### Error Handling

```typescript
// ✅ Good - Specific error handling
try {
  const product = await getProduct(id);
  return product;
} catch (error) {
  if (error instanceof NotFoundError) {
    logger.warn(`Product ${id} not found`);
    return null;
  }
  logger.error('Failed to fetch product', { id, error });
  throw new ServiceError('Product fetch failed');
}

// ❌ Bad - Silent failure
try {
  return await getProduct(id);
} catch (error) {
  return null;
}
```

---

## 🧪 Testing Requirements

### Test Coverage

**Minimum coverage requirements**:
- Overall: 80%
- New code: 90%
- Critical paths: 100%

### Test Types

**1. Unit Tests** (required for all new code):
```typescript
describe('ProductService', () => {
  describe('calculateDiscount', () => {
    it('should apply 10% discount for premium users', () => {
      const result = calculateDiscount(100, 'premium');
      expect(result).toBe(90);
    });

    it('should not apply discount for regular users', () => {
      const result = calculateDiscount(100, 'regular');
      expect(result).toBe(100);
    });
  });
});
```

**2. Integration Tests** (for API endpoints):
```typescript
describe('POST /api/products', () => {
  it('should create a new product', async () => {
    const response = await request(app)
      .post('/api/products')
      .send({ name: 'Test Product', price: 99.99 })
      .expect(201);

    expect(response.body).toHaveProperty('id');
    expect(response.body.name).toBe('Test Product');
  });
});
```

**3. E2E Tests** (for critical flows):
```typescript
test('user can complete checkout', async ({ page }) => {
  await page.goto('/products');
  await page.click('[data-testid="add-to-cart"]');
  await page.goto('/checkout');
  await page.fill('[name="cardNumber"]', '4242424242424242');
  await page.click('[data-testid="submit-order"]');
  await expect(page.locator('.success-message')).toBeVisible();
});
```

### Running Tests

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Run specific test file
npm test -- products.test.ts

# Run in watch mode
npm test -- --watch

# Run E2E tests
npm run test:e2e
```

---

## 📚 Documentation

### Code Documentation

**JSDoc for public APIs**:
```typescript
/**
 * Fetches a product by ID
 * @param id - The product ID
 * @returns Promise resolving to product data
 * @throws {NotFoundError} If product doesn't exist
 * @example
 * const product = await getProduct('prod_123');
 */
export async function getProduct(id: string): Promise<Product> {
  // Implementation
}
```

### Documentation Updates

When making changes, update:
- [ ] README.md (if features/setup changes)
- [ ] API.md (if API changes)
- [ ] CHANGELOG.md (all changes)
- [ ] JSDoc comments (for new/modified functions)
- [ ] Wiki pages (for major features)

### Changelog Format

```markdown
## [2.1.0] - 2026-02-15

### Added
- Product search with Elasticsearch integration (#123)
- Real-time inventory updates (#124)

### Changed
- Improved API response times by 40% (#125)
- Updated UI design system (#126)

### Fixed
- Resolved payment processing bug (#127)
- Fixed authentication token expiry issue (#128)

### Security
- Patched XSS vulnerability in product descriptions (#129)
```

---

## 👥 Community

### Communication Channels

- **Slack**: #product-platform-dev
- **Discussions**: [GitHub Discussions](https://github.com/acme/product-platform/discussions)
- **Email**: dev@acme.com

### Getting Help

1. **Check Documentation** first
2. **Search Issues** for similar problems
3. **Ask in Discussions** for general questions
4. **Create Issue** for bugs or feature requests
5. **Join Slack** for real-time help

### Weekly Sync

- **When**: Every Tuesday at 10:00 AM PST
- **Where**: Zoom (link in Slack)
- **Agenda**: PR reviews, roadmap, blockers

---

## 🎯 Issue Guidelines

### Creating Issues

**Bug Report**:
```markdown
## Bug Description
Clear description of the bug

## Steps to Reproduce
1. Go to '...'
2. Click on '....'
3. See error

## Expected Behavior
What should happen

## Actual Behavior
What actually happens

## Environment
- OS: macOS 14
- Browser: Chrome 120
- Version: 2.1.0

## Screenshots
[If applicable]
```

**Feature Request**:
```markdown
## Problem Statement
What problem does this solve?

## Proposed Solution
How should it work?

## Alternatives Considered
What other options did you consider?

## Additional Context
Any other relevant information
```

---

## ✅ Definition of Done

A task is considered done when:

- [ ] Code is written and reviewed
- [ ] Tests are written and passing
- [ ] Documentation is updated
- [ ] Code is merged to develop
- [ ] Feature is deployed to staging
- [ ] QA has verified functionality
- [ ] Product Owner has accepted

---

## 🏆 Recognition

Contributors will be recognized in:
- README.md contributors section
- Monthly contributor spotlight in newsletter
- Annual contributor awards

---

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

## 🙏 Thank You!

Your contributions make this project better for everyone. We appreciate your time and effort!

For questions, reach out to the maintainers:
- Jane Smith - @jsmith - jane.smith@acme.com
- John Doe - @jdoe - john.doe@acme.com

---

**Last Updated**: February 2026
