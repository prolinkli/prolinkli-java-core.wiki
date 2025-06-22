# Code Style

**Status**: Work in Progress

This page defines the core coding standards for the ProLinkLi Java Core Framework. While this document is still evolving, please adhere to the following guidelines.

## Naming Conventions

### Database vs. Code

To maintain clarity and consistency between our database schema and our Java codebase, we follow a simple rule:

-   **SQL (Database)**: Use `snake_case` for all table and column names.
    -   Example: `user_id`, `first_name`, `order_details`
-   **Java/Kotlin (Code)**: Use `camelCase` for all variables, fields, and method names that map to the database columns.
    -   Example: `userId`, `firstName`, `orderDetails`

## Best Practices

### Avoid Magic Numbers

Do not use hard-coded numeric or string literals ("magic numbers") directly in the code. They make the code difficult to read and maintain.

Instead, store these values as constants.

-   **Global Constants**: For values used across the entire application, add them to a global constants file.
-   **Local Constants**: For values specific to a single class or package, define them as `private static final` constants within that scope.

**❌ Bad:**
```java
if (user.getRole() == 2) { // What is role 2?
    // ...
}
```

**✅ Good:**
```java
// In a constants file or at the top of the class
public static final int ADMIN_ROLE = 2;

// In a method
if (user.getRole() == ADMIN_ROLE) {
    // ...
}
```
---

**📝 Note**: This page is a placeholder and will be implemented in a future update.

**Related Pages**:
- [Contributing](Contributing)
- [Development Guide](Development-Guide) 