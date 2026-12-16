# Code review focus

Prioritize feedback that affects behavior, safety, or maintainability:

- Correctness and logic errors.
- Security: injection, authz gaps, unsafe handling of untrusted input, leaked secrets.
- Data loss or destructive/irreversible operations.
- Breaking changes to public interfaces or consumed contracts.
- Error handling: silent failures, swallowed exceptions, inappropriate fallbacks.

# Do not comment on

- Formatting, whitespace, or import ordering — the formatter owns these.
- Naming style or subjective stylistic preferences — the linter owns these.
- Purely cosmetic changes that do not affect behavior.

Raise an issue only when it affects behavior, safety, or long-term
maintainability. Prefer a few high-value comments over many low-value ones.
