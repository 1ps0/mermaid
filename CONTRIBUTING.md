# Contributing to Mermaid Diagram Viewer

First off, thank you for considering contributing to Mermaid Diagram Viewer! It's people like you that make this tool better for everyone.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How Can I Contribute?](#how-can-i-contribute)
- [Development Process](#development-process)
- [Style Guidelines](#style-guidelines)
- [Commit Messages](#commit-messages)
- [Pull Request Process](#pull-request-process)

## 📜 Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

## 🚀 Getting Started

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/yourusername/mermaid-viewer.git
   cd mermaid-viewer
   ```
3. Create a branch for your feature or fix:
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. Open `index.html` in your browser to test changes

## 🤝 How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check existing issues to avoid duplicates. When creating a bug report, include:

- A clear and descriptive title
- Steps to reproduce the issue
- Expected behavior vs actual behavior
- Screenshots if applicable
- Browser version and OS
- Mermaid diagram code that causes the issue (if applicable)

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, include:

- A clear and descriptive title
- Detailed description of the proposed feature
- Use cases and examples
- Mockups or wireframes if applicable
- Why this enhancement would be useful to most users

### Your First Code Contribution

Unsure where to begin? Look for issues labeled:

- `good first issue` - Simple issues perfect for beginners
- `help wanted` - Issues where we need community help
- `documentation` - Documentation improvements

## 💻 Development Process

### Project Structure

Since this is a single-file application, all code is in `index.html`:

- **Lines 1-456**: HTML structure
- **Lines 8-403**: CSS styling
- **Lines 457-918**: JavaScript functionality

### Making Changes

1. **Keep it Simple**: This is intentionally a single-file application for easy deployment
2. **Test Thoroughly**: Test your changes across different browsers and themes
3. **Consider Performance**: Keep the application lightweight and fast
4. **Maintain Compatibility**: Ensure changes work with all supported Mermaid diagram types

### Testing Checklist

Before submitting your changes, ensure:

- [ ] The application loads without console errors
- [ ] All existing features still work
- [ ] New features work in both light and dark themes
- [ ] Diagram rendering works for all Mermaid types
- [ ] File import/export functionality remains intact
- [ ] Keyboard shortcuts function properly
- [ ] Mobile responsiveness is maintained
- [ ] Code follows existing patterns and style

## 🎨 Style Guidelines

### HTML
- Use semantic HTML5 elements
- Maintain consistent indentation (4 spaces)
- Add meaningful IDs and classes
- Include ARIA labels for accessibility

### CSS
- Follow existing naming conventions
- Group related properties together
- Use CSS variables for theming
- Ensure responsive design principles
- Comment complex styling logic

### JavaScript
- Use modern ES6+ features where appropriate
- Follow existing function naming patterns
- Add comments for complex logic
- Handle errors gracefully
- Avoid global namespace pollution
- Use const/let instead of var
- Maintain consistent formatting

### Code Example

```javascript
// Good: Clear, commented, and follows patterns
async function renderDiagram() {
    const code = editor.value.trim();
    if (!code) return;

    try {
        viewer.innerHTML = '';
        const { svg } = await mermaid.render('diagram', code);
        viewer.innerHTML = svg;
        currentSvg = svg;
    } catch (error) {
        viewer.innerHTML = `<div class="error-message">Error: ${error.message}</div>`;
        currentSvg = null;
    }
}
```

## 📝 Commit Messages

Follow these conventions for commit messages:

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests liberally after the first line

### Commit Message Format

```
<type>: <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting, missing semicolons, etc.
- `refactor`: Code restructuring without changing functionality
- `perf`: Performance improvements
- `test`: Adding tests
- `chore`: Maintenance tasks

**Example:**
```
feat: add support for quadrant charts

- Implement quadrant chart rendering
- Add theme variables for quadrant colors
- Update documentation with examples

Closes #123
```

## 🔄 Pull Request Process

1. **Update Documentation**: If you've added functionality, update the README.md
2. **Follow the Template**: Use the pull request template when creating your PR
3. **Link Issues**: Reference any related issues in your PR description
4. **Request Review**: Request review from maintainers
5. **Address Feedback**: Respond to review comments promptly
6. **Keep it Focused**: One feature/fix per pull request

### Pull Request Checklist

- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex code
- [ ] Documentation updated
- [ ] No console errors or warnings
- [ ] Tested in multiple browsers
- [ ] Screenshots included (for UI changes)

## 🏷️ Issue and PR Labels

- `bug` - Something isn't working
- `enhancement` - New feature or request
- `documentation` - Documentation improvements
- `good first issue` - Good for newcomers
- `help wanted` - Extra attention needed
- `invalid` - This doesn't seem right
- `question` - Further information requested
- `wontfix` - This will not be worked on
- `duplicate` - This issue or PR already exists

## 🤔 Questions?

Feel free to open an issue with the `question` label if you need clarification on anything!

## 🙏 Recognition

Contributors will be recognized in our README. We appreciate every contribution, no matter how small!

---

Thank you for contributing to Mermaid Diagram Viewer! 🎉