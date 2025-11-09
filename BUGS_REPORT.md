# Bug Report - Equipment Passports Application

## Critical Bugs

### 1. JWT Payload Mismatch - Authentication Broken
**Location:** `V2/equip-passports/backend/src/middleware.js:44`
**Severity:** CRITICAL

**Description:**
The `authGuard` middleware extracts `payload.login` from the JWT token, but the token is actually signed with `authId` (not `login`) in `auth.js:49-56`.

**Code:**
```javascript
// middleware.js:44
req.user = {
  id: payload.id,
  login: payload.login,  // ❌ payload.login is undefined!
  role: payload.role,
  areaId: payload.areaId || null,
  departmentId: payload.departmentId || null,
};

// auth.js:49-56
const access = jwt.sign(
  {
    id: user.id,
    authId: user.authId,  // ✅ It's authId, not login
    role,
    areaId: user.areaId,
    departmentId: user.departmentId,
  },
  JWT_SECRET,
  { expiresIn: "15m" }
);
```

**Impact:** All authenticated requests will have `req.user.login` set to `undefined`, which could break features that depend on this field.

**Fix:** Change `login: payload.login` to `authId: payload.authId` in middleware.js:44

---

### 2. Silent Error Swallowing in Refresh Token Creation
**Location:** `V2/equip-passports/backend/src/routes/auth.js:73`
**Severity:** CRITICAL

**Description:**
When creating a refresh token in the database, errors are silently swallowed using `.catch(() => {})`. If the database operation fails, the user will receive authentication cookies but won't have a valid refresh token in the database.

**Code:**
```javascript
await prisma.refreshToken.create({
  data: {
    token: refresh,
    userId: user.id,
    expiresAt: new Date(Date.now() + 7 * 24 * 60 * 60 * 1000),
  },
}).catch(() => {});  // ❌ Silently ignoring errors
```

**Impact:** Users may appear authenticated but will fail to refresh their tokens later, leading to unexpected logouts.

**Fix:** Either handle the error properly or at minimum log it for debugging.

---

### 3. WebSocket CORS Wildcard
**Location:** `V2/equip-passports/backend/src/ws.js:10`
**Severity:** CRITICAL (Security)

**Description:**
WebSocket server allows connections from any origin with `cors: { origin: "*" }`.

**Code:**
```javascript
io = new Server(httpServer, {
  cors: { origin: "*" }, // ⚠️ лучше ограничить фронтовыми доменами
});
```

**Impact:** Any website can connect to your WebSocket server and potentially receive sensitive real-time updates about work orders.

**Fix:** Use the same origin validation as the REST API (from `middleware.js`).

---

### 4. Database Schema Mismatch - User.login Does Not Exist
**Location:** `V2/equip-passports/backend/src/enums.js:109-143`
**Severity:** CRITICAL

**Description:**
The `materializeWorkOrder` function references `user.login` field in multiple places (lines 109, 113, 120, 142), but based on the database queries throughout the codebase, the User model has `authId` and `fio` fields, not `login`.

**Code:**
```javascript
issuedBy: row.issuedBy
  ? { id: row.issuedBy.id, fio: row.issuedBy.fio, login: row.issuedBy.login }  // ❌
  : null,

acceptedBy: row.acceptedBy
  ? { id: row.acceptedBy.id, fio: row.acceptedBy.fio, login: row.acceptedBy.login }  // ❌
  : null,

completedBy: row.completedBy
  ? { id: row.completedBy.id, fio: row.completedBy.fio, login: row.completedBy.login }  // ❌
  : null,

author: c.author
  ? { id: c.author.id, fio: c.author.fio, login: c.author.login }  // ❌
  : null,
```

**Impact:** All work order responses will have `login: undefined` for users, potentially breaking frontend displays.

**Fix:** Replace `login` with `authId` in all these locations.

---

### 5. CompletedBy Relation Type Mismatch
**Location:** `V2/equip-passports/backend/src/enums.js:119-121` and `workorders.js:224-227`
**Severity:** CRITICAL

**Description:**
In `workorders.js`, `completedBy` is created as a many-to-many relation (array of users), but in the materializer it's treated as a single object.

**Code:**
```javascript
// workorders.js:224-227
completedBy: {
  create: (completedByIds?.length ? completedByIds : [req.user.id]).map((uid) => ({
    user: { connect: { id: uid } },
  })),
},

// enums.js:119-121
completedBy: row.completedBy
  ? { id: row.completedBy.id, fio: row.completedBy.fio, login: row.completedBy.login }
  : null,
```

**Impact:** Runtime error - trying to access properties on an array as if it were an object. The API will crash when returning completed work orders.

**Fix:** Change the materializer to handle `completedBy` as an array:
```javascript
completedBy: row.completedBy?.map(cb => ({
  id: cb.user.id,
  fio: cb.user.fio,
  authId: cb.user.authId
})) || [],
```

---

### 6. Race Condition in Area Deletion
**Location:** `V2/equip-passports/backend/src/areas.js:82-96`
**Severity:** CRITICAL

**Description:**
When deleting an area, work orders are deleted at line 82, but then the code tries to delete `workOrderAttachment` and `comment` records by querying through orders (lines 89-94) that no longer exist.

**Code:**
```javascript
// Line 82: Delete all work orders
await prisma.workOrder.deleteMany({ where: { areaId: id } });

// Lines 85-95: Try to delete related data through already-deleted orders
const eqList = await prisma.equipment.findMany({ where: { areaId: id } });
for (const eq of eqList) {
  await prisma.equipmentDocument.deleteMany({ where: { equipmentId: eq.id } });
  await prisma.equipmentAttribute.deleteMany({ where: { equipmentId: eq.id } });
  await prisma.workOrderAttachment.deleteMany({
    where: { order: { equipmentId: eq.id } },  // ❌ Orders already deleted!
  });
  await prisma.comment.deleteMany({
    where: { order: { equipmentId: eq.id } },  // ❌ Orders already deleted!
  });
}
```

**Impact:** The deletion will likely fail with a database error. Even if it doesn't fail, attachments and comments won't be properly deleted.

**Fix:** Delete workOrderAttachment and comment records BEFORE deleting work orders, or use cascade deletion in the database schema.

---

## High Priority Bugs

### 7. No File Size Limit on Uploads
**Location:** `V2/equip-passports/backend/src/workorders.js:30`
**Severity:** HIGH (Security/DoS)

**Description:**
The multer configuration has no file size limits, allowing users to upload arbitrarily large files.

**Code:**
```javascript
const upload = multer({ storage });
```

**Impact:** Potential for DoS attacks by uploading very large files, filling up disk space.

**Fix:** Add file size limits:
```javascript
const upload = multer({
  storage,
  limits: { fileSize: 10 * 1024 * 1024 } // 10MB limit
});
```

---

### 8. Missing Error Handling in WebSocket Promises
**Location:** `V2/equip-passports/backend/src/ws.js:121-135, 143-157`
**Severity:** HIGH

**Description:**
Promise chains in `notifyCommentAdded` and `notifyAttachmentAdded` don't have error handlers.

**Code:**
```javascript
prisma.workOrder.findUnique({
  // ... query
}).then((order) => {
  if (order) notifyOrderUpdated(order);
}); // ❌ No .catch()
```

**Impact:** Unhandled promise rejections if database queries fail, potentially crashing the Node.js process in strict mode.

**Fix:** Add `.catch(err => console.error('Error in WebSocket notification:', err))`

---

## Medium Priority Bugs

### 9. Missing Validation for Area ID
**Location:** `V2/equip-passports/backend/src/equipment.js:263`
**Severity:** MEDIUM

**Description:**
`Number(areaId)` could result in `NaN` if areaId is an invalid string, which would cause a database error.

**Code:**
```javascript
const item = await prisma.equipment.create({
  data: {
    // ...
    areaId: Number(areaId),  // ❌ Could be NaN
    // ...
  },
```

**Impact:** Cryptic database errors instead of clear validation messages.

**Fix:** Validate before conversion:
```javascript
const numAreaId = Number(areaId);
if (Number.isNaN(numAreaId)) {
  return res.status(400).json({ error: "Invalid areaId" });
}
```

---

### 10. Unintended Undefined Updates
**Location:** `V2/equip-passports/backend/src/users.js:61-64`
**Severity:** MEDIUM

**Description:**
The PUT endpoint allows updating user profile with `undefined` values for `fio` and `position`, which could overwrite existing data with null/undefined.

**Code:**
```javascript
const { fio, position } = req.body || {};
const updated = await prisma.user.update({
  where: { id: req.user.id },
  data: { fio, position },  // ❌ Could be undefined
  include: { area: true, department: true },
});
```

**Impact:** Users could accidentally clear their name/position by sending an empty request.

**Fix:** Only update fields that are provided:
```javascript
const data = {};
if (fio !== undefined) data.fio = fio;
if (position !== undefined) data.position = position;
const updated = await prisma.user.update({
  where: { id: req.user.id },
  data,
  include: { area: true, department: true },
});
```

---

### 11. Missing HTTP-Only Cookie Validation
**Location:** `V2/equip-passports/backend/src/routes/auth.js:20`
**Severity:** MEDIUM

**Description:**
The `secure` flag for cookies is only enabled in production based on `NODE_ENV`, but if the environment variable is not set or is set to something other than "production", cookies will be insecure even in production.

**Code:**
```javascript
secure: process.env.NODE_ENV === "production", // ⚠️ в проде только HTTPS
```

**Impact:** Cookies could be transmitted over HTTP in production if NODE_ENV is misconfigured.

**Fix:** Use a more explicit check or default to true:
```javascript
secure: process.env.NODE_ENV !== "development",
```

---

### 12. Inconsistent Department Filtering
**Location:** `V2/equip-passports/backend/src/workorders.js:42-44`
**Severity:** MEDIUM

**Description:**
When a user with role "uchastok" has no `areaId`, the filter is set to `-1`, which might not be the intended behavior (should probably return empty results or error).

**Code:**
```javascript
if (req.user.role === "uchastok") {
  where.areaId = req.user.areaId || -1;  // ❌ -1 is probably invalid
} else if (req.user.role === "sluzhba") {
  where.assignments = { some: { departmentId: req.user.departmentId || -1 } };  // ❌
}
```

**Impact:** Users might see unexpected results or database errors.

**Fix:** Return an error or empty array when required IDs are missing:
```javascript
if (req.user.role === "uchastok") {
  if (!req.user.areaId) return res.json([]);
  where.areaId = req.user.areaId;
}
```

---

## Summary

**Total Bugs Found:** 12
- **Critical:** 6
- **High:** 2
- **Medium:** 4

**Most Critical Issues to Fix First:**
1. Bug #5: CompletedBy relation type mismatch (will crash the app)
2. Bug #1: JWT payload mismatch (breaks authentication)
3. Bug #4: User.login field doesn't exist (breaks API responses)
4. Bug #6: Race condition in area deletion (breaks deletion)
5. Bug #3: WebSocket CORS wildcard (security vulnerability)
6. Bug #2: Silent error swallowing (breaks token refresh)
