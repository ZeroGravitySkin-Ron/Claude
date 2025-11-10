# Architecture Overview - Quantum Backend

Complete guide to the layered architecture pattern used in Quantum Skincare's Express/TypeScript backend.

## Table of Contents

- [Layered Architecture Pattern](#layered-architecture-pattern)
- [Request Lifecycle](#request-lifecycle)
- [Middleware Chain](#middleware-chain)
- [Directory Structure Rationale](#directory-structure-rationale)
- [Module Organization](#module-organization)
- [Separation of Concerns](#separation-of-concerns)

---

## Layered Architecture Pattern

### The Three Core Layers

```
┌─────────────────────────────────────┐
│         HTTP Request                │
└───────────────┬─────────────────────┘
                ↓
┌─────────────────────────────────────┐
│  Layer 1: ROUTES                    │
│  - Route definitions only           │
│  - Middleware registration          │
│  - Delegate to controllers          │
│  - NO business logic                │
└───────────────┬─────────────────────┘
                ↓
┌─────────────────────────────────────┐
│  Layer 2: CONTROLLERS               │
│  - Request/response handling        │
│  - Call services or DAOs            │
│  - Format responses                 │
│  - Wrapped with asyncHandler        │
└───────────────┬─────────────────────┘
                ↓
┌─────────────────────────────────────┐
│  Layer 3a: SERVICES (Optional)      │
│  - Complex business logic           │
│  - Orchestrate multiple DAOs        │
│  - External API integration         │
│  - No HTTP knowledge                │
└───────────────┬─────────────────────┘
                ↓
┌─────────────────────────────────────┐
│  Layer 3b: DAOs                     │
│  - Database access via Prisma       │
│  - Located in @quantum/data-access  │
│  - Type-safe queries                │
│  - Reusable across services         │
└───────────────┬─────────────────────┘
                ↓
┌─────────────────────────────────────┐
│     Database (PostgreSQL/RDS)       │
└─────────────────────────────────────┘
```

### Why This Architecture?

**Testability:**
- Each layer can be tested independently
- Easy to mock DAOs and services
- Clear test boundaries

**Maintainability:**
- Changes isolated to specific layers
- Business logic separate from HTTP concerns
- Easy to locate bugs

**Reusability:**
- DAOs shared via @quantum/data-access library
- Services can be used by routes, background jobs, scripts
- Business logic not tied to HTTP

**Type Safety:**
- Shared types from @quantum/shared-types
- Shared validation from @quantum/shared-validation
- End-to-end type safety via monorepo

---

## Request Lifecycle

### Complete Flow Example

```typescript
1. HTTPS Request → CloudFront/ALB → Express (apps/backend)
   ↓
2. Security & Setup Middleware (app.ts):
   - helmet() - Security headers
   - corsMiddleware - CORS validation
   - stripApiPrefix - Normalize legacy /api/* routes
   - rateLimiter - Per-IP rate limiting
   ↓
3. Request Parsing:
   - express.json() - Parse JSON body
   - express.urlencoded() - Parse form data
   - createRequestLogger() - Structured logging
   ↓
4. Route Matching:
   - /health → healthRouter (unauthenticated)
   - /v1/* → apiRouter (versioned routes)
   ↓
5. Authentication Middleware (if protected):
   - requireAuthClerk:
     → requireClerkToken - Validates JWT from Clerk
     → requireDbUser - Loads user from database
     → Attaches user payload to req.user
   ↓
6. Additional Middleware (route-specific):
   - validateRequest({ body: schema }) - Zod validation
   - checkQuota - Quota verification
   - requireConsent - Consent gate
   ↓
7. Controller Function (wrapped with asyncHandler):
   - Extracts data from req (params, body, query)
   - Calls service or DAO
   - Formats response with createSuccessResponse()
   - Throws custom errors (ValidationError, NotFoundError, etc.)
   ↓
8. Response or Error:
   SUCCESS PATH:
   - Controller returns response via res.json()

   ERROR PATH:
   - asyncHandler catches thrown error
   - errorHandler middleware formats error response
   - Returns standardized error JSON
```

### Example: User Consent Acceptance

```typescript
// 1. Route Definition (routes/users.ts)
router.post('/me/consent', acceptConsent);

// 2. Controller with Middleware (controllers/users.controller.ts)
export const acceptConsent: RequestHandler[] = [
    // Validate input against Zod schema
    validateRequest({ body: consentSchemas.acceptConsent }),

    // Main handler (asyncHandler catches errors)
    asyncHandler(async (req: Request, res: Response) => {
        // 3. Get authenticated user
        const user = getUserPayload(req);
        if (!user) {
            throw new UnauthorizedError();
        }

        // 4. Call service for complex logic
        const clientIp = extractClientIp(req);
        const ipGeo = await getIpGeolocation(clientIp);

        // 5. Call DAO for database access
        const consentRecord = await createConsentAudit({
            userId: user.id,
            profile: payload.profile,
            version: payload.consentVersion,
            // ... more fields
        });

        // 6. Structured logging
        logger.info({
            userId: user.id,
            event: 'consent.accepted'
        }, 'Consent accepted successfully');

        // 7. Return formatted response
        res.json(createSuccessResponse(
            { consentVersion: consentRecord.version },
            'Consent accepted successfully'
        ));
    })
];
```

---

## Middleware Chain

### App-Level Middleware (app.ts)

Order matters! Middleware executes in registration order:

```typescript
// 1. Trust proxy (for rate limiting behind reverse proxy)
app.set('trust proxy', 1);

// 2. Security headers (helmet)
app.use(helmet());

// 3. CORS validation
app.use(corsMiddleware);

// 4. Legacy API prefix normalization
app.use(stripApiPrefix);

// 5. Rate limiting (per IP)
app.use(rateLimiter);

// 6. Webhooks (BEFORE body parsing to preserve raw body)
app.use(webhooksRouter);

// 7. Body parsing
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true, limit: '10mb' }));

// 8. Request logging (structured with Pino)
app.use(createRequestLogger());

// 9. Health checks (unauthenticated)
app.use('/health', healthRouter);
app.use('/v1/health', healthRouter);

// 10. CloudFront origin verification (staging/prod)
app.use(requireCloudFrontOrigin);

// 11. Static assets
app.use('/assets', express.static(path.join(__dirname, 'assets')));

// 12. Versioned API routes
app.use('/v1', apiRouter);

// 13. 404 handler
app.use('*', notFoundHandler);

// 14. Global error handler (MUST BE LAST)
app.use(errorHandler);
```

### Route-Level Middleware

```typescript
// Authentication
router.get('/me', requireAuthClerk, getMe);

// Validation + Authentication
router.post('/me/consent',
    validateRequest({ body: consentSchemas.acceptConsent }),
    requireAuthClerk,
    acceptConsent
);

// Multiple middleware composition
router.post('/analysis',
    requireAuthClerk,
    requireConsent,
    checkQuota,
    asyncHandler(createAnalysis)
);
```

---

## Directory Structure Rationale

### Feature-Based Organization

```
apps/backend/src/
├── controllers/         # Request handlers grouped by feature
│   ├── users.controller.ts
│   ├── skin-analysis.controller.ts
│   ├── history.controller.ts
│   └── quota/
│       └── quota.controller.ts
│
├── services/            # Business logic organized by domain
│   ├── clerk/          # Clerk API integration
│   │   └── user-sync.ts
│   ├── consent/        # Consent profile determination
│   │   ├── draft-consent.ts
│   │   └── profile-selector.ts
│   ├── geo/            # IP geolocation
│   │   └── ipapi-client.ts
│   ├── skin-analysis/  # Analysis orchestration
│   │   ├── stream-validator.ts
│   │   └── analysis-processor.ts
│   ├── storage/        # S3 operations
│   │   └── s3-service.ts
│   └── treatment/      # Treatment recommendations
│       └── treatment-selector.ts
│
├── routes/              # Route definitions
│   ├── index.ts        # Root router (combines all routes)
│   ├── users.ts
│   ├── skin-analysis.ts
│   ├── history.ts
│   └── webhooks.ts
│
├── middleware/          # Express middleware
│   ├── auth-clerk.ts   # Clerk authentication
│   ├── validation.ts   # Zod validation wrapper
│   ├── error-handler.ts # Global error handling
│   ├── request-logger.ts # Pino logging
│   ├── cors.ts
│   ├── rate-limit.ts
│   ├── consent.ts      # Consent gate
│   └── quota.ts        # Quota checking
│
├── types/               # Backend-specific types
│   ├── api-responses.ts
│   └── express-auth.ts
│
├── utils/               # Utilities
│   ├── logger.ts       # Pino logger setup
│   └── errors.ts       # Custom error classes
│
├── __tests__/           # Tests
│   ├── integration/
│   └── utils/
│
├── app.ts               # Express app + middleware chain
└── main.ts              # Entry point + secret initialization
```

### Why This Structure?

**Feature Grouping:**
- Related code lives together (user routes + user controller)
- Easy to find all code for a feature
- Clear domain boundaries

**Services by Domain:**
- Complex business logic extracted to services
- Services can orchestrate multiple DAOs
- Testable without HTTP layer

**Shared Libraries:**
- DAOs in `libs/data-access` (reusable across apps)
- Types in `libs/shared/types` (frontend + backend)
- Validation in `libs/shared/validation` (frontend + backend)

---

## Module Organization

### Express App Initialization (app.ts)

```typescript
import express from 'express';
import helmet from 'helmet';
import { corsMiddleware } from './middleware/cors.js';
import { errorHandler } from './middleware/error-handler.js';
import apiRouter from './routes/index.js';

const app = express();

// Security & parsing
app.use(helmet());
app.use(corsMiddleware);
app.use(express.json());

// Routes
app.use('/v1', apiRouter);

// Error handling (must be last)
app.use(errorHandler);

export default app;
```

### Server Entry Point (main.ts)

```typescript
import { initializeSecrets } from './services/secrets-manager.js';
import { logger } from './utils/logger.js';

// Global error handlers
process.on('unhandledRejection', (reason) => {
    logger.fatal({ err: reason }, 'Unhandled promise rejection');
    process.exit(1);
});

async function startServer() {
    // Initialize secrets (AWS Secrets Manager in staging/prod)
    await initializeSecrets();

    // Import app after secrets loaded
    const { default: app } = await import('./app.js');

    const port = process.env.PORT || 5000;
    app.listen(port, () => {
        logger.info({ port }, `Server listening`);
    });
}

startServer();
```

---

## Separation of Concerns

### Route Layer

**Responsibility:** Route definition and middleware registration only

```typescript
// ✅ GOOD: Clean route definitions
router.get('/me', requireAuthClerk, getMe);
router.post('/consent', validateRequest({ body: consentSchemas.acceptConsent }), acceptConsent);

// ❌ BAD: Business logic in routes
router.get('/me', async (req, res) => {
    const user = await getUserByClerkId(req.auth.userId);
    const personalInfo = await getPersonalInfo(user.id);
    // 50+ more lines...
});
```

### Controller Layer

**Responsibility:** Request/response handling, call services/DAOs

```typescript
// ✅ GOOD: Controller delegates to service/DAO
export const getMe = asyncHandler(async (req, res) => {
    const user = getUserPayload(req);
    if (!user) throw new UnauthorizedError();

    const personalInfo = await getPersonalInfo(user.id);
    res.json(createSuccessResponse({ ...user, personalInfo }));
});

// ❌ BAD: Database logic in controller
export const getMe = asyncHandler(async (req, res) => {
    const user = await prisma.users.findUnique({
        where: { clerk_user_id: req.auth.userId },
        include: { personal_info: true }
    });
    // Direct Prisma usage should be in DAOs
});
```

### Service Layer

**Responsibility:** Complex business logic, orchestration

```typescript
// ✅ GOOD: Service orchestrates multiple operations
export async function syncDraftConsent({
    userId,
    clientIp,
    declaredGeo
}: SyncDraftParams) {
    // 1. Determine effective profile
    const ipGeo = await getIpGeolocation(clientIp);
    const { effectiveProfile } = determineEffectiveProfile(ipGeo, declaredGeo);

    // 2. Get required version
    const requiredVersion = getRequiredVersion(effectiveProfile);

    // 3. Upsert draft via DAO
    const draft = await upsertDraftConsent({
        userId,
        profile: effectiveProfile,
        version: requiredVersion
    });

    return { effectiveProfile, requiredVersion, draft };
}
```

### DAO Layer (libs/data-access)

**Responsibility:** Database access abstraction

```typescript
// ✅ GOOD: DAO encapsulates Prisma query
export async function getUserByClerkId(clerkUserId: string): Promise<UserApp | null> {
    return prisma.users.findUnique({
        where: { clerk_user_id: clerkUserId },
        select: {
            id: true,
            email: true,
            tier: true,
            analysis_quota: true,
            consent: true
        }
    });
}
```

---

## Integration with Monorepo Libraries

### Data Access Layer (@quantum/data-access)

```typescript
// Located in: libs/data-access/src/lib/dao/
import {
    getUserByClerkId,
    upsertUserFromClerk,
    createConsentAudit,
    getPersonalInfo
} from '@quantum/data-access';

// All Prisma operations go through DAOs
const user = await getUserByClerkId(clerkUserId);
```

### Shared Types (@quantum/shared-types)

```typescript
// Type contracts shared between frontend and backend
import type {
    UserApp,
    ConsentProfile,
    ConsentContextResponse,
    ScanResult
} from '@quantum/shared-types';
```

### Shared Validation (@quantum/shared-validation)

```typescript
// Zod schemas used by both frontend (client) and backend (security)
import { consentSchemas, z } from '@quantum/shared-validation';

// Backend validates for security
validateRequest({ body: consentSchemas.acceptConsent })

// Frontend validates for UX (same schema)
const result = consentSchemas.acceptConsent.safeParse(data);
```

---

## Summary

**Key Principles:**

1. **Routes define routes** - No logic, just delegation
2. **Controllers handle requests** - Call services/DAOs, format responses
3. **Services contain complex logic** - Orchestrate multiple operations
4. **DAOs abstract database** - Centralized in @quantum/data-access
5. **Middleware handles cross-cutting** - Auth, logging, validation, errors
6. **Shared libraries ensure consistency** - Types, validation, DAOs

**Benefits:**

- Clear separation of concerns
- Easy to test each layer
- Type-safe end-to-end
- Reusable code via monorepo
- Consistent patterns across the application

---

**Related:**
- [routing-and-controllers.md](routing-and-controllers.md) - Route and controller patterns
- [middleware-guide.md](middleware-guide.md) - Middleware implementation
- [services-and-repositories.md](services-and-repositories.md) - Service patterns
- [database-patterns.md](database-patterns.md) - DAO and Prisma usage
