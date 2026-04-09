---
name: comment-code
description: Add or improve code comments using best practices. Use when the user asks to comment code, add comments, document a function/class, or improve existing comments.
allowed-tools: Read Edit Grep Glob
---

When commenting code, follow these best practices sourced from the [Google Style Guides](https://google.github.io/styleguide/) and [daily.dev code commenting guide](https://daily.dev/blog/10-code-commenting-best-practices-for-developers):

## Core Principles

1. **Explain the WHY, not the WHAT** — never restate what the code obviously does; explain intent, reasoning, and non-obvious decisions
2. **Keep comments concise** — one clear sentence is better than a paragraph
3. **Never use comments to excuse bad code** — if code needs explanation, consider improving it first
4. **Keep comments up to date** — outdated comments are worse than no comments

## When to Comment

- Complex or non-obvious logic
- Business rules or domain-specific decisions
- Workarounds, known limitations, or gotchas
- Public APIs (functions, classes, modules)
- Assumptions or preconditions that aren't enforced by types

## When NOT to Comment

- Self-explanatory code (`i++  # increment i`)
- Personal notes or jokes
- Code that speaks for itself via good naming

---

## Language-Specific Formatting

### Python (Google Python Style Guide)
- Docstrings: triple double-quotes `"""`, required for all public functions, classes, modules
- Structure: one-line summary (≤80 chars, ends with `.`), blank line, then detail
- Sections: `Args:`, `Returns:`/`Yields:`, `Raises:` — use hanging indent for long descriptions
- Block comments: `# ` with a space, at least 2 spaces from code, complete sentences
- Inline comments: 2 spaces before `#`, only for non-obvious code
- TODOs: `# TODO: crbug.com/issue - Explanation.`

```python
def fetch_user(user_id: int) -> User:
    """Fetches a user record from the database by ID.

    Args:
        user_id: The unique identifier of the user to retrieve.

    Returns:
        The User object corresponding to the given ID.

    Raises:
        ValueError: If user_id is not a positive integer.
        NotFoundError: If no user exists with the given ID.
    """
```

### JavaScript / TypeScript (Google JS Style Guide)
- Use `//` for implementation comments (NOT `/** */` for non-API comments)
- JSDoc (`/** */`) only for public APIs, classes, and exported functions
- Each JSDoc line starts with ` * `, aligned with the opening `/**`
- Method descriptions start with a third-person verb phrase (e.g., "Returns...", "Computes...")
- Parameter name comments for non-obvious args: `/* paramName= */ value`
- Single-line JSDoc: `/** @tag content */`

```javascript
/**
 * Computes the total price including tax for a given order.
 * @param {!Order} order The order to compute the total for.
 * @param {number} taxRate The tax rate as a decimal (e.g., 0.08 for 8%).
 * @return {number} The total price including tax.
 */
function computeTotal(order, taxRate) {
  // Apply tax after summing line items to avoid floating-point drift
  const subtotal = order.items.reduce((sum, item) => sum + item.price, 0);
  return subtotal * (1 + taxRate);
}
```

### Java (Google Java Style Guide)
- Javadoc (`/** */`) for all public classes, methods, and fields
- First sentence is the summary fragment (no subject, ends with `.`)
- Use `@param`, `@return`, `@throws` tags
- Block comments: `//` with a space, at same indent level as code

### General (all languages)
- Indent comments to match surrounding code
- Use complete sentences with proper capitalization and punctuation
- No horizontal alignment of comments across lines (maintenance burden)
- No trailing whitespace

---

## Steps

1. Read the file(s) to understand the existing code and any existing comments
2. Identify the language and apply the appropriate formatting rules above
3. Add or improve:
   - Module/file-level docstring (if public or complex)
   - Class-level docstring
   - Function/method docstrings for all public or non-trivial functions
   - Inline/block comments only where logic is non-obvious
4. Remove or rewrite any redundant, stale, or "what not why" comments
5. Be consistent — match the style of any existing comments in the file unless they violate these rules
