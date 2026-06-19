# Contributing to Sweethome

Thank you for your interest in contributing to Sweethome! We welcome all contributions and appreciate your help in making this project better.

## 📋 Table of Contents
- [Getting Started](#getting-started)
- [Code of Conduct](#code-of-conduct)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Submitting Changes](#submitting-changes)
- [Style Guidelines](#style-guidelines)
- [Questions?](#questions)

## Getting Started

1. **Fork the repository** on GitHub
2. **Clone your fork** locally
3. **Create a new branch** for your feature or fix
4. **Make your changes** following our guidelines
5. **Submit a pull request** with a clear description

## Code of Conduct

Please note that this project is released with a [Contributor Code of Conduct](CODE_OF_CONDUCT.md). By participating in this project you agree to abide by its terms.

## How to Contribute

### Reporting Bugs
- Check if the bug is already reported in [Issues](https://github.com/seeethome321/Sweethome/issues)
- If not, create a new issue with:
  - Clear, descriptive title
  - Detailed description of the bug
  - Steps to reproduce
  - Expected vs. actual behavior
  - Screenshots/videos if applicable
  - Your environment information

### Suggesting Enhancements
- Check existing [Issues](https://github.com/seeethome321/Sweethome/issues) for similar suggestions
- Create a new issue with:
  - Clear, descriptive title
  - Detailed description of the enhancement
  - Why this enhancement would be useful
  - Possible implementation approach

### Contributing Code
- Look for issues labeled `good first issue` or `help wanted`
- Comment on an issue to express interest
- Fork and create a feature branch
- Follow the style guidelines (see below)
- Make your changes and test thoroughly
- Submit a pull request

## Development Setup

1. **Fork and clone**
   ```bash
   git clone https://github.com/YOUR-USERNAME/Sweethome.git
   cd Sweethome
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Start development server**
   ```bash
   npm start
   # or
   yarn start
   ```

5. **Make your changes**
   - Keep commits focused and logical
   - Write clear commit messages
   - Reference issues when applicable

6. **Run tests**
   ```bash
   npm test
   # or
   yarn test
   ```

## Submitting Changes

1. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

2. **Open a Pull Request** with:
   - Clear title describing the changes
   - Description of what was changed and why
   - Reference to related issues
   - Screenshots for UI changes
   - Test results confirming the feature works

3. **Respond to feedback** from maintainers
   - Be open to suggestions
   - Make requested changes promptly
   - Re-request review when ready

## Style Guidelines

### JavaScript/React
```javascript
// Use meaningful variable names
const propertyName = "Downtown Apartment";

// Use consistent indentation (2 spaces)
function fetchProperties() {
  return api.get('/properties')
    .then(response => response.data)
    .catch(error => console.error(error));
}

// Use functional components and hooks
function PropertyCard({ property }) {
  const [isExpanded, setIsExpanded] = useState(false);
  
  return (
    <div className="property-card">
      <h3>{property.name}</h3>
      {isExpanded && <p>{property.description}</p>}
    </div>
  );
}
```

### CSS/Styling
```css
/* Use BEM naming convention */
.property-card {
  border: 1px solid #ddd;
  padding: 20px;
  border-radius: 4px;
}

.property-card__title {
  font-size: 18px;
  margin-bottom: 10px;
  color: #333;
}

.property-card--featured {
  border-color: #007bff;
  background-color: #f0f7ff;
}
```

### Testing
```javascript
// Write meaningful test descriptions
describe('PropertyCard', () => {
  it('should display property name correctly', () => {
    // Test implementation
  });

  it('should handle empty tenant list gracefully', () => {
    // Test implementation
  });
});
```

## General Guidelines

- Use clear, descriptive names for variables and functions
- Keep functions small and focused on a single task
- Add comments for complex or non-obvious code
- Use consistent formatting throughout
- Ensure responsive design across all screen sizes
- Write tests for new features
- Update documentation with changes
- Follow the existing code patterns

## Commit Messages

Write clear commit messages following this format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

Types: feat, fix, docs, style, refactor, test, chore

Example:
```
feat(properties): add bulk property upload feature

Added ability to upload multiple properties via CSV file.
- Parse CSV file format
- Validate data before upload
- Show progress indicator

Closes #123
```

## Pull Request Process

1. Update code and pass all tests
2. Update README.md and documentation
3. Add tests for new features
4. Get approval from maintainers
5. Squash commits if requested
6. Merge your changes

## Recognition

Contributors will be recognized in:
- [CONTRIBUTORS.md](CONTRIBUTORS.md)
- GitHub contributors page
- Project announcements

## Questions?

- Ask in the [Discussions](https://github.com/seeethome321/Sweethome/discussions)
- Open an issue for guidance
- Check existing documentation
- Email the maintainers

---

**Thank you for contributing to Sweethome! 🙏**