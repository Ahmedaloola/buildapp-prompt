# API contract design — [shared | detailed | free] [B-K]

- When to read: when creating or changing any endpoint or integration.

## Rules

1. Define request, response, error shape, auth, and pagination in the contract before implementation.
2. Errors are structured and stable: code, message, and field details; never leak stack traces or secrets.
3. Version breaking changes; keep backward compatibility for existing clients or provide a migration path.
4. Validate every input at the boundary and authorize every object access on the server.

## Forbidden

- Ad-hoc error strings, unversioned breaking changes, or trusting client-sent prices, roles, or ids.

## Verify before done

- [ ] Contract tests pass for success, validation, auth, and not-found cases.

- Source note: Inspired by anthropics/skills mcp-builder (Apache-2.0) themes; original text.
