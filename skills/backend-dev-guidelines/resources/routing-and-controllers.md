# Routing and Controllers - Quantum Backend

Complete guide to clean route definitions and controller patterns in Quantum Skincare backend.

## Table of Contents

- [Routes: Routing Only](#routes-routing-only)
- [Controller Pattern with asyncHandler](#controller-pattern-with-asynchandler)
- [Authentication Integration](#authentication-integration)
- [Validation Integration](#validation-integration)
- [Good Examples](#good-examples)
- [Anti-Patterns](#anti-patterns)
- [Refactoring Guide](#refactoring-guide)
- [Error Handling](#error-handling)
- [HTTP Status Codes](#http-status-codes)

---

## Routes: Routing Only

### The Golden Rule

**Routes should ONLY:**
- ✅ Define route paths
- ✅ Register middleware
- ✅ Delegate to controller functions

**Routes should NEVER:**
- ❌ Contain business logic
- ❌ Access database directly
- ❌ Implement validation logic (use validateRequest middleware)
- ❌ Format complex responses
- ❌ Handle errors manually (asyncHandler does this)

### Clean Route Pattern

```typescript
// routes/users.ts
import { Router } from 'express';
import { requireAuthClerk } from '../middleware/auth-clerk.js';
import { validateRequest } from '../middleware/validation.js';
import { consentSchemas } from '@quantum/shared-validation';
import {
    syncCurrentUser,
    deleteMe,
    getConsentContext,
    acceptConsent
} from '../controllers/users.controller.js';

const router = Router();

// ✅ CLEAN: Route definition with middleware delegation
router.post('/sync', requireClerkToken, syncCurrentUser);
router.delete('/me', requireAuthClerk, deleteMe);
router.get('/me/consent/context', requireAuthClerk, getConsentContext);
router.post('/me/consent', acceptConsent); // Middleware in controller array

export { router as usersRouter };
```

### Route Index Pattern

```typescript
// routes/index.ts
import { Router } from 'express';
import { skinAnalysisRouter } from './skin-analysis.js';
import { usersRouter } from './users.js';
import { streakRouter } from './streak.js';
import { historyRouter } from './history.js';
import { quotaRouter } from './quota.js';

const router = Router();

// Mount feature routers
router.use('/analysis', skinAnalysisRouter);
router.use('/users', usersRouter);
router.use('/streak', streakRouter);
router.use('/history', historyRouter);
router.use('/quota', quotaRouter);

export default router;
```

---

## Controller Pattern with asyncHandler

### Basic Controller Function

Controllers in Quantum are simple async functions wrapped with `asyncHandler`:

```typescript
// controllers/users.controller.ts
import type { Request, Response } from 'express';
import { asyncHandler } from '../middleware/error-handler.js';
import { createSuccessResponse } from '../types/api-responses.js';
import { getUserPayload } from '../types/express-auth.js';
import { getPersonalInfo } from '@quantum/data-access';
import { UnauthorizedError } from '../utils/errors.js';

// Simple controller function
export const getMe = asyncHandler(async (req: Request, res: Response) => {
    // 1. Get authenticated user
    const user = getUserPayload(req);
    if (!user) {
        throw new UnauthorizedError();
    }

    // 2. Fetch additional data via DAO
    const personalInfo = await getPersonalInfo(user.id);

    // 3. Return formatted response
    res.json(createSuccessResponse(
        { ...user, personalInfo },
        'User retrieved successfully'
    ));
});
```

### Controller with Middleware Array

For validation or multiple middleware, export as array:

```typescript
import { RequestHandler } from 'express';
import { validateRequest } from '../middleware/validation.js';
import { consentSchemas } from '@quantum/shared-validation';

export const acceptConsent: RequestHandler[] = [
    // 1. Validation middleware (runs first)
    validateRequest({ body: consentSchemas.acceptConsent }),

    // 2. Main handler (wrapped with asyncHandler)
    asyncHandler(async (req: Request, res: Response) => {
        const user = getUserPayload(req);
        if (!user) throw new UnauthorizedError();

        const payload = req.body; // Type-safe after validation

        // Process consent acceptance
        const consentRecord = await createConsentAudit({
            userId: user.id,
            profile: payload.profile,
            version: payload.consentVersion,
            // ...
        });

        logger.info({
            userId: user.id,
            event: 'consent.accepted'
        }, 'Consent accepted');

        res.json(createSuccessResponse(
            { consentVersion: consentRecord.version },
            'Consent accepted successfully'
        ));
    })
];
```

### Why asyncHandler?

`asyncHandler` automatically catches errors from async functions:

```typescript
// middleware/error-handler.ts
export const asyncHandler = (fn: Function): RequestHandler => {
    return (req: Request, res: Response, next: NextFunction) => {
        Promise.resolve(fn(req, res, next)).catch(next);
    };
};

// Without asyncHandler (BAD):
router.get('/me', async (req, res) => {
    try {
        const user = await getUser(req.params.id);
        res.json(user);
    } catch (error) {
        // Manual error handling - error prone
        res.status(500).json({ error: 'Internal error' });
    }
});

// With asyncHandler (GOOD):
router.get('/me', asyncHandler(async (req, res) => {
    const user = await getUser(req.params.id);
    res.json(user);
    // Errors automatically caught and sent to errorHandler
}));
```

---

## Authentication Integration

### Clerk Authentication Middleware

```typescript
// middleware/auth-clerk.ts
import { requireAuth } from '@clerk/express';

// Step 1: Validate JWT token
export const requireClerkToken: RequestHandler = asyncHandler(async (req, res, next) => {
    await runMiddleware(requireAuth(), req, res);
    const auth = getClerkAuth(req);
    if (!auth?.userId) throw new UnauthorizedError();
    next();
});

// Step 2: Load user from database
export const requireDbUser: RequestHandler = asyncHandler(async (req, res, next) => {
    const auth = getClerkAuth(req);
    const appUser = await getUserByClerkId(auth.userId);
    if (!appUser) throw new ConflictError('User not found. Complete onboarding.');

    setUserPayload(req, {
        id: appUser.id,
        email: appUser.email,
        tier: appUser.tier,
        consent: appUser.consent
    });
    next();
});

// Combined auth (most routes use this)
export const requireAuthClerk: RequestHandler[] = [
    requireClerkToken,
    requireDbUser
];
```

### Using Auth in Controllers

```typescript
import { getUserPayload } from '../types/express-auth.js';

export const getMe = asyncHandler(async (req: Request, res: Response) => {
    // After requireAuthClerk middleware, user is guaranteed to exist
    const user = getUserPayload(req);
    if (!user) throw new UnauthorizedError(); // Defensive check

    // user.id is our database user ID (not Clerk ID)
    // user.email, user.tier, user.consent are available
    const data = await getSomeData(user.id);

    res.json(createSuccessResponse(data));
});
```

---

## Validation Integration

### Zod Schema Validation

```typescript
// Shared validation schemas from @quantum/shared-validation
import { consentSchemas } from '@quantum/shared-validation';

// Use validateRequest middleware
export const acceptConsent: RequestHandler[] = [
    validateRequest({ body: consentSchemas.acceptConsent }),
    asyncHandler(async (req, res) => {
        // req.body is now type-safe and validated
        const { profile, consentVersion, processing } = req.body;
        // ...
    })
];
```

### Custom Validation

```typescript
import { z } from 'zod';

const updateProfileSchema = z.object({
    name: z.string().min(1).max(100),
    age: z.number().int().min(18).max(120),
    email: z.string().email()
});

export const updateProfile: RequestHandler[] = [
    validateRequest({ body: updateProfileSchema }),
    asyncHandler(async (req, res) => {
        const validatedData = req.body;
        // Process validated data...
    })
];
```

---

## Good Examples

### Example 1: Simple GET Endpoint

```typescript
// routes/quota.ts
import { Router } from 'express';
import { requireAuthClerk } from '../middleware/auth-clerk.js';
import { getQuota } from '../controllers/quota/quota.controller.js';

const router = Router();
router.get('/', requireAuthClerk, getQuota);
export { router as quotaRouter };

// controllers/quota/quota.controller.ts
export const getQuota = asyncHandler(async (req: Request, res: Response) => {
    const user = getUserPayload(req);
    if (!user) throw new UnauthorizedError();

    const quota = await getQuotaInfo(user.id);

    res.json(createSuccessResponse(quota, 'Quota retrieved'));
});
```

### Example 2: POST with Validation

```typescript
// routes/history.ts
router.post('/comparisons',
    requireAuthClerk,
    requireConsent,
    createComparison
);

// controllers/comparison.controller.ts
export const createComparison: RequestHandler[] = [
    validateRequest({
        body: z.object({
            scanId1: z.string().uuid(),
            scanId2: z.string().uuid()
        })
    }),
    asyncHandler(async (req, res) => {
        const user = getUserPayload(req);
        if (!user) throw new UnauthorizedError();

        const { scanId1, scanId2 } = req.body;

        // Verify ownership
        const scans = await getScansById([scanId1, scanId2], user.id);
        if (scans.length !== 2) {
            throw new NotFoundError('Scans');
        }

        // Calculate comparison
        const comparison = await calculateComparison(scans[0], scans[1]);

        logger.info({
            userId: user.id,
            scanId1,
            scanId2,
            event: 'comparison.created'
        }, 'Comparison created');

        res.status(201).json(createSuccessResponse(
            comparison,
            'Comparison created'
        ));
    })
];
```

### Example 3: DELETE Endpoint

```typescript
// routes/users.ts
router.delete('/me', requireAuthClerk, deleteMe);

// controllers/users.controller.ts
export const deleteMe = asyncHandler(async (req: Request, res: Response) => {
    const auth = getClerkAuth(req);
    if (!auth?.userId) throw new UnauthorizedError();

    // Background deletion (don't wait)
    deleteUserData(auth.userId).catch((error) => {
        logger.error({ error, clerkUserId: auth.userId }, 'Background deletion failed');
    });

    // Delete from Clerk
    await clerkClient.users.deleteUser(auth.userId);

    res.json(createSuccessResponse({ ok: true }, 'User deleted'));
});
```

### Example 4: Streaming Response

```typescript
// routes/skin-analysis.ts
router.post('/stream',
    requireAuthClerk,
    requireConsent,
    checkQuota,
    streamAnalysis
);

// controllers/skin-analysis.controller.ts
export const streamAnalysis = asyncHandler(async (req: Request, res: Response) => {
    const user = getUserPayload(req);
    if (!user) throw new UnauthorizedError();

    // Set SSE headers
    res.setHeader('Content-Type', 'text/event-stream');
    res.setHeader('Cache-Control', 'no-cache');
    res.setHeader('Connection', 'keep-alive');

    try {
        // Stream processing...
        for await (const chunk of processStream()) {
            res.write(`data: ${JSON.stringify(chunk)}\n\n`);
        }

        res.write('data: [DONE]\n\n');
        res.end();
    } catch (error) {
        logger.error({ error, userId: user.id }, 'Stream error');
        res.write(`data: ${JSON.stringify({ error: 'Stream failed' })}\n\n`);
        res.end();
    }
});
```

---

## Anti-Patterns

### ❌ Business Logic in Routes

```typescript
// BAD: 200 lines of logic in route handler
router.post('/consent', async (req, res) => {
    try {
        const user = await getUserByClerkId(req.auth.userId);
        const clientIp = req.headers['x-forwarded-for'] || req.ip;
        const ipGeo = await fetch(`https://ipapi.co/${clientIp}/json/`);
        const geoData = await ipGeo.json();
        // 150 more lines...
        res.json({ success: true });
    } catch (error) {
        res.status(500).json({ error: 'Failed' });
    }
});

// GOOD: Delegate to controller
router.post('/consent', acceptConsent);
```

### ❌ Direct Database Access

```typescript
// BAD: Prisma in controller
export const getUser = asyncHandler(async (req, res) => {
    const user = await prisma.users.findUnique({
        where: { id: req.params.id }
    });
    res.json(user);
});

// GOOD: Use DAO
export const getUser = asyncHandler(async (req, res) => {
    const user = await getUserById(req.params.id);
    res.json(createSuccessResponse(user));
});
```

### ❌ Manual Error Handling

```typescript
// BAD: Try-catch everywhere
export const getUser = async (req: Request, res: Response) => {
    try {
        const user = await getUserById(req.params.id);
        res.json(user);
    } catch (error) {
        res.status(500).json({ error: 'Failed' });
    }
};

// GOOD: Let asyncHandler catch errors
export const getUser = asyncHandler(async (req, res) => {
    const user = await getUserById(req.params.id);
    res.json(createSuccessResponse(user));
    // Errors automatically caught
});
```

### ❌ Not Using Response Helpers

```typescript
// BAD: Manual response formatting
res.json({
    success: true,
    data: user,
    message: 'User retrieved'
});

// GOOD: Use helper
res.json(createSuccessResponse(user, 'User retrieved'));
```

---

## Refactoring Guide

### Step 1: Extract Route Logic to Controller

**Before:**
```typescript
router.post('/analyze', async (req, res) => {
    // 100 lines of logic
});
```

**After:**
```typescript
// routes/skin-analysis.ts
router.post('/analyze', analyzeImage);

// controllers/skin-analysis.controller.ts
export const analyzeImage = asyncHandler(async (req, res) => {
    // Logic here
});
```

### Step 2: Add Validation Middleware

**Before:**
```typescript
export const createUser = asyncHandler(async (req, res) => {
    if (!req.body.email || !req.body.name) {
        throw new ValidationError('Missing fields');
    }
    // ...
});
```

**After:**
```typescript
const createUserSchema = z.object({
    email: z.string().email(),
    name: z.string().min(1)
});

export const createUser: RequestHandler[] = [
    validateRequest({ body: createUserSchema }),
    asyncHandler(async (req, res) => {
        // req.body is validated
    })
];
```

### Step 3: Extract Business Logic to Service

**Before:**
```typescript
export const acceptConsent = asyncHandler(async (req, res) => {
    const clientIp = extractClientIp(req);
    const ipGeo = await getIpGeolocation(clientIp);
    const profile = determineProfile(ipGeo);
    // 50 more lines...
});
```

**After:**
```typescript
export const acceptConsent = asyncHandler(async (req, res) => {
    const user = getUserPayload(req);
    const clientIp = extractClientIp(req);

    // Service handles complex logic
    const result = await processConsentAcceptance({
        userId: user.id,
        clientIp,
        payload: req.body
    });

    res.json(createSuccessResponse(result));
});
```

---

## Error Handling

### Throwing Errors in Controllers

```typescript
import {
    ValidationError,
    NotFoundError,
    UnauthorizedError,
    QuotaExceededError
} from '../utils/errors.js';

export const getResource = asyncHandler(async (req, res) => {
    const user = getUserPayload(req);

    // Throw specific errors - errorHandler will format response
    if (!user) {
        throw new UnauthorizedError();
    }

    const resource = await getResourceById(req.params.id);
    if (!resource) {
        throw new NotFoundError('Resource');
    }

    if (resource.userId !== user.id) {
        throw new ForbiddenError('Cannot access this resource');
    }

    res.json(createSuccessResponse(resource));
});
```

### Global Error Handler

```typescript
// middleware/error-handler.ts
export const errorHandler: ErrorRequestHandler = (err, req, res, next) => {
    // AppError (custom errors)
    if (err instanceof AppError) {
        return res.status(err.statusCode).json(
            createErrorResponse(err.message, err.code)
        );
    }

    // Zod validation errors
    if (err instanceof z.ZodError) {
        return res.status(400).json(
            createErrorResponse('Validation failed', 'VALIDATION_ERROR', err.errors)
        );
    }

    // Clerk errors
    if (err.status === 401 || err.statusCode === 401) {
        return res.status(401).json(
            createErrorResponse('Unauthorized', 'UNAUTHORIZED')
        );
    }

    // Unknown errors
    logger.error({ err, requestId: req.requestId }, 'Unhandled error');
    return res.status(500).json(
        createErrorResponse('Internal server error', 'INTERNAL_ERROR')
    );
};
```

---

## HTTP Status Codes

### Common Status Codes

| Code | Meaning | Use Case |
|------|---------|----------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST (resource created) |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Validation error |
| 401 | Unauthorized | Missing/invalid auth token |
| 403 | Forbidden | Valid auth but insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Resource already exists |
| 429 | Too Many Requests | Rate limit or quota exceeded |
| 500 | Internal Server Error | Unhandled server error |
| 503 | Service Unavailable | Service down or misconfigured |

### Usage Examples

```typescript
// 200 OK (default)
res.json(createSuccessResponse(data));

// 201 Created
res.status(201).json(createSuccessResponse(created, 'Resource created'));

// 400 Bad Request
throw new ValidationError('Invalid email format');

// 401 Unauthorized
throw new UnauthorizedError();

// 403 Forbidden
throw new ForbiddenError('Insufficient permissions');

// 404 Not Found
throw new NotFoundError('User');

// 409 Conflict
throw new ConflictError('User already exists');

// 429 Too Many Requests
throw new QuotaExceededError('Daily quota exceeded', quota, used, resetDate);
```

---

## Summary

**Key Principles:**

1. **Routes define routes** - No logic
2. **Controllers handle requests** - Use asyncHandler
3. **Validate with middleware** - validateRequest + Zod
4. **Authenticate with middleware** - requireAuthClerk
5. **Use response helpers** - createSuccessResponse/createErrorResponse
6. **Throw custom errors** - Let errorHandler format responses
7. **Log structured data** - Pino with context
8. **Extract complex logic** - Move to services

**Benefits:**

- Clean, readable code
- Consistent error handling
- Type-safe validation
- Automatic error catching
- Standardized responses

---

**Related:**
- [architecture-overview.md](architecture-overview.md) - Overall architecture
- [middleware-guide.md](middleware-guide.md) - Middleware patterns
- [validation-patterns.md](validation-patterns.md) - Zod validation
- [async-and-errors.md](async-and-errors.md) - Error handling
