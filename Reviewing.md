# Reviewing Guidelines

This guide provides a structured approach to reviewing pull requests (PRs) for the ProLinkLi Java Core Framework. The goal of a code review is not just to find faults, but to ensure collective code ownership, share knowledge, and improve the overall quality of our software.

## The Human Element: A Two-Way Street

Successful code reviews depend on empathy and mutual respect from everyone involved.

### For the Reviewer: Be a Coach, Not a Critic

Remember that we are all a team. The goal is to make not only the software better but each other better developers. Frame your feedback constructively and respectfully.

- **Assume good intent**: Your teammate has done their best.
- **Be kind and empathetic**: Phrase comments as suggestions, not demands.
- **Explain your reasoning**: Link to documentation or explain *why* a change is needed.

**Instead of:** "This is wrong."
**Try:** "Could you clarify the reasoning here? My understanding was that we handle this differently because of X."

### For the Author: Embrace the Opportunity for Growth

Receiving feedback is a gift that helps you grow. Reviews are meant to ensure that the project is successful, and by extension, that you are successful too.

- **Don't take it personally**: Feedback is about the code, not about you. Reviews may feel discouraging at times, but they are a fast track to becoming a better developer.
- **Seek to understand**: If a comment is unclear, ask for clarification.
- **Show respect**: The reviewer is investing their time to help you and the project succeed. A healthy review process is built on mutual respect.

## Review Workflow

Follow this linear roadmap when reviewing a PR. The process is divided into three phases, starting with the most critical issues.

```mermaid
graph TD
    subgraph "Phase 1: Critical Issues (Blockers)"
        A[Start Review] --> B{Is the code functionally correct?};
        B -->|No| Block1[🔴 Blocker: Request changes for faulty logic];
        B -->|Yes| C{Are there security vulnerabilities?};
        C -->|Yes| Block2[🔴 Blocker: Request changes for security];
        C -->|No| D{Are there debug logs?};
        D -->|Yes| Block3[🔴 Blocker: Request removal of logs];
        D -->|No| E{Are tests passing and sufficient?};
        E -->|Yes| F[Move to Phase 2];
        E -->|No| Block4[🔴 Blocker: Request test fixes/additions];
    end

    subgraph "Phase 2: Code Quality (Semi-Blockers)"
        F --> G{Does it follow project structure?};
        G -->|No| SemiBlock1[🟡 Suggest file moves];
        G -->|Yes| H{Does it follow naming conventions?};
        H -->|No| SemiBlock2[🟡 Suggest renaming];
        H -->|Yes| I{Are magic numbers avoided?};
        I -->|No| SemiBlock3[🟡 Suggest using constants];
        I -->|Yes| J[Move to Phase 3];
    end

    subgraph "Phase 3: Nitpicks & Style"
        J --> K{Does it follow framework conventions?};
        K -->|No| Nit1[🟢 Comment on conventions];
        K -->|Yes| L{Any other minor style issues?};
        L -->|No| M[✅ Approve];
        L -->|Yes| Nit2[🟢 Comment on style];
        Nit1 --> L;
        Nit2 --> M;
    end
```

## Review Categories

### 🔴 Blockers

These are critical issues that **must** be resolved before a PR can be merged. If you find a blocker, you should request changes.

- **Faulty Code**: The code does not work as intended, contains bugs, or fails to address the requirements.
- **Security Vulnerabilities**: Introduces security risks such as SQL injection, XSS, or improper handling of credentials.
- **Broken or Missing Tests**: The PR breaks existing tests, or new functionality is not covered by tests.
- **Debug Logs**: Presence of temporary debugging logs like `System.out.println()`, `console.log()`, or other verbose logging not intended for production.
- **Performance Issues**: The change introduces significant performance regressions.

### 🟡 Semi-Blockers

These are issues related to code quality and maintainability. While not critical bugs, they should be addressed to keep the codebase clean. Use your judgment; a PR with many semi-blockers might warrant a change request.

- **Bad File Positioning**: A file is created in the wrong directory or package (e.g., a service class in a repository package).
- **Wrong Naming Conventions**: Does not follow the project's established naming conventions for classes, methods, variables, etc.
- **Magic Numbers**: Use of unexplained numeric literals. These should be replaced with named constants for clarity.
- **Redundancy**: Duplicated code that could be refactored into a shared method or class.
- **Lack of Null Checks**: Potential for `NullPointerException` where objects are not validated before use.
- **Wrong Framework Conventions**: Not adhering to the established patterns of our framework.

### 🟢 Nitpicks

These are minor stylistic preferences that don't affect functionality but can improve readability and consistency. They should be left as comments and **should not block a PR** from being merged. The author can choose to address them in a follow-up PR.

- **Field vs. Constructor Injection**: Suggesting changing `@Autowired` on a field to constructor injection for better testability.
- **Minor Style Inconsistencies**: Small deviations from the [Code Style](Code-Style) that don't impact readability significantly.
- **Alternative Implementation**: Suggesting a different way to implement something that is a matter of preference rather than a clear improvement.

---

**Related Pages**:
- [Contributing](Contributing)
- [Code Style](Code-Style) 