During the development of the EscapeRoom game, our team encountered several challenges. Here's an overview of the main issues we faced and how we addressed them:

## 1. Code Refactoring

**Challenge**: Improving and restructuring the code without breaking existing functionality.

**Solution**:
- Adopted an incremental approach to refactoring.
- Relied on unit tests to maintain stability during the process.
- Regularly reviewed changes to ensure they didn't introduce new bugs.

## 2. Understanding Existing Codebase

**Challenge**: Comprehending the existing codebase and each other's code.

**Solution**:
- Focused on improving code readability and documentation.
- Held regular code review sessions to discuss changes and clarify implementations.
- Used comments and XML documentation to explain complex parts of the code.

## 3. Git Merging Issues

**Challenge**: Encountered difficulties when merging work from different branches.

**Solution**:
- Established a clear branching strategy (e.g., feature branches, development branch, main branch).
- Increased communication about the changes being made to avoid conflicts.
- Used Git's rebase feature when appropriate to maintain a cleaner history.

## 4. Implementing the Dialog System

**Challenge**: Creating a flexible and easy-to-manage dialog system.

**Solution**:
- Designed a JSON-based structure for dialog content.
- Implemented a branching dialog system using a tree-like structure.
- Utilized LINQ for efficient loading and querying of dialog data.

## 5. Balancing Game Difficulty

**Challenge**: Creating levels that progressively increase in difficulty without becoming frustrating.

**Solution**:
- Designed three distinct levels with increasing complexity.
- Playtested extensively and adjusted based on feedback.
- Implemented a time limit to add challenge while keeping the game accessible.

## 6. Console-Based Rendering

**Challenge**: Creating an engaging visual experience within the limitations of a console application.

**Solution**:
- Used ASCII characters creatively to represent different game elements.
- Implemented color coding to enhance visual distinction between objects.
- Designed levels to be visually interesting despite the constraints of text-based graphics.

By addressing these challenges, we were able to create a robust and enjoyable EscapeRoom game. These solutions not only improved the current project but also provided valuable learning experiences for future game development endeavors.