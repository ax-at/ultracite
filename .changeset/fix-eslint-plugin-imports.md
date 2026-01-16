---
"ultracite": patch
---

Fix ESLint configuration issues:
- Correct @tanstack/eslint-plugin-query imports to use default exports
- Use spread syntax instead of Object.assign to avoid mutating frozen ESLint config object (ESLint 9.39.2+)
