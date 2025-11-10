# Backend Development Guidelines - Resource Files

## Status: OUTDATED ⚠️

The resource files in this directory reference patterns from a different microservices architecture and are **not applicable to Quantum Skincare**.

### Outdated Patterns Referenced

- **BaseController pattern** - Quantum uses functional controllers with `asyncHandler`
- **Sentry integration** - Quantum uses Pino structured logging
- **unifiedConfig** - Quantum uses direct `process.env` access
- **Generic SSO middleware** - Quantum uses Clerk-specific authentication
- **Repository pattern** - Quantum uses DAOs from `@quantum/data-access`

### Files to Ignore

- `architecture-overview.md` - References microservices not used in Quantum
- `routing-and-controllers.md` - BaseController pattern (not used)
- `services-and-repositories.md` - Repository pattern (use DAOs instead)
- `validation-patterns.md` - May have some useful patterns but needs review
- `sentry-and-monitoring.md` - Quantum uses Pino, not Sentry
- `middleware-guide.md` - May have some useful patterns but needs review
- `database-patterns.md` - References direct Prisma usage (use DAOs)
- `configuration.md` - unifiedConfig pattern (not used)
- `async-and-errors.md` - May have useful patterns but needs review
- `testing-guide.md` - May have useful patterns but needs review
- `complete-examples.md` - Examples from different architecture

### Recommended Action

Create new resource files specific to Quantum Skincare patterns:

1. **quantum-architecture.md** - Quantum's layered architecture, request flow from CLAUDE.md
2. **clerk-authentication.md** - Clerk integration, `requireAuthClerk`, middleware composition
3. **dao-patterns.md** - Using `@quantum/data-access` DAOs, best practices
4. **error-handling.md** - `asyncHandler` wrapper, custom error classes, error middleware
5. **validation-guide.md** - Zod with `validateRequest` middleware, shared schemas
6. **logging-guide.md** - Pino logger, structured logging, `requestId` tracking
7. **response-patterns.md** - `createSuccessResponse`, `createErrorResponse` helpers
8. **testing-guide.md** - Jest testing patterns for Quantum backend
9. **middleware-guide.md** - Creating middleware, composition patterns
10. **quota-enforcement.md** - Quota checking, tier management, rate limiting

### Quick Reference

Until new resource files are created, refer to:

- **CLAUDE.md** in project root for comprehensive architecture overview
- **SKILL.md** in this directory for updated patterns and examples
- Existing code in `apps/backend/src/` for real-world examples

---

**Note**: These resource files should be rewritten or removed to avoid confusion. The main SKILL.md file has been updated with correct Quantum patterns.
