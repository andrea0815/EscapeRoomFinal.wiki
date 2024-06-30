When contributing to the EscapeRoom project, please adhere to the following coding conventions. These guidelines ensure consistency across the codebase and make it easier for all contributors to read and maintain the code.

## Commit Message Structure

We follow a structured commit message format to provide clarity and consistency in our version history.

### Format

```
<type>[optional scope]: <description>
```

#### Types

- `feat`: New feature
- `fix`: Bug fix
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `docs`: Documentation only changes
- `style`: Changes that do not affect the meaning of the code (white-space, formatting, etc.)
- `test`: Adding missing tests or correcting existing tests
- `chore`: Changes to the build process or auxiliary tools and libraries

#### Scope (Optional)

The scope provides additional contextual information, e.g., (login), (database), etc.

#### Description

A brief description of the change, written in imperative mood.

### Examples

- `feat(login): add two-factor authentication`
- `fix(payment): correct currency conversion error`
- `refactor(database): simplify query function`

## C# Coding Style

- Use PascalCase for class names and method names.
- Use camelCase for method arguments and local variables.
- Use meaningful and descriptive names for variables, methods, and classes.
- Add comments for complex logic, but prefer self-explanatory code.
- Keep methods short and focused on a single task.
- Use readonly fields where possible.
- Prefer composition over inheritance.

## Documentation

- Use XML comments for public methods and classes.
- Keep README files up to date with any significant changes.

## Testing

- Write unit tests for new functionality.
- Ensure all tests pass before submitting a pull request.

By following these conventions, we maintain a clean, consistent, and easily understandable codebase. This helps all contributors, current and future, to work more efficiently on the project.