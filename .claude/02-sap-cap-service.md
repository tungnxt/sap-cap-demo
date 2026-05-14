# SAP CAP — Service Definition & Custom Logic

## Purpose
Expose CDS entities as OData V4 services and add custom business logic via event handlers.
Two parts: (1) `.cds` file declares what is exposed and to whom, (2) `.js` file adds logic.

## File locations
- `srv/<name>-service.cds`   — service definition
- `srv/<name>-service.js`    — custom handler (same base name, auto-loaded by CAP)

---

## Service Definition (.cds)

### Simple projection (most common)
```cds
using { sap.capire.incidents as my } from '../db/schema';

service ProcessorService {
  entity Incidents  as projection on my.Incidents;
  annotate my.Customers with @cds.autoexpose; // expose Customers as read-only side-car
}
```

### With role-based authorization
```cds
service AdminService @(requires: 'admin') {
  entity Customers as projection on my.Customers; // full CRUD, admin only
}
```

### With bound actions
```cds
service TravelService @(path:'/processor') {
  @(restrict: [
    { grant: 'READ',                                    to: 'authenticated-user' },
    { grant: ['rejectTravel','acceptTravel'],           to: 'reviewer' },
    { grant: ['*'],                                     to: 'processor' },
    { grant: ['*'],                                     to: 'admin' }
  ])
  entity Travel as projection on my.Travel actions {
    action createTravelByTemplate() returns Travel;
    action rejectTravel();
    action acceptTravel();
    action deductDiscount(percent: Percentage not null) returns Travel;
  };
}
```

### @cds.autoexpose
Attach to an entity in the *schema* (not service) to make CAP auto-include it in any service
that references it via association — without needing an explicit `entity X as projection` line.
```cds
// in schema.cds or srv/*.cds
annotate my.Customers with @cds.autoexpose;
```

---

## Custom Handler (.js)

### Class pattern (recommended — incidents-app style)
```javascript
const cds = require('@sap/cds')

class ProcessorService extends cds.ApplicationService {
  init() {
    const { Incidents } = this.entities

    // BEFORE handler — runs before the DB operation
    this.before('UPDATE', Incidents, async req => {
      const closed = await SELECT.one(1).from(req.subject).where`status.code = 'C'`
      if (closed) req.reject`Can't modify a closed incident!`
    })

    // Auto-set urgency based on title keyword
    this.before(['CREATE', 'UPDATE'], Incidents, req => {
      if (req.data.title?.match(/urgent/i))
        req.data.urgency_code = 'H'
    })

    return super.init() // ALWAYS call super.init() last
  }
}

module.exports = { ProcessorService }
```

---

## Event Hook Reference

| Hook | When it runs | Typical use |
|---|---|---|
| `this.before(event, entity, fn)` | Before DB operation | Validate, enrich req.data, reject |
| `this.on(event, entity, fn)` | Instead of default DB op | Custom READ/WRITE logic, call next() to chain |
| `this.after(event, entity, fn)` | After DB operation | Enrich response, send notifications |

**Events:** `'READ'`, `'CREATE'`, `'UPDATE'`, `'DELETE'`, `'SAVE'`, `'NEW'`, `'CANCEL'`
Use arrays for multiple events: `['CREATE', 'UPDATE']`

---

## Handler API

### req object — key properties

| Property | Type | Description |
|---|---|---|
| `req.data` | object | Request payload (CREATE/UPDATE body) — mutable |
| `req.subject` | CQN | Reference to the target entity/key |
| `req.user` | User | `req.user.id`, `req.user.is('role')` |
| `req.params` | array | URL key parameters `[{ID:'...'}]` |
| `req.event` | string | `'CREATE'`, `'UPDATE'`, etc. |
| `req.target` | EntityDef | The CDS entity definition |

### Reject a request
```javascript
req.reject(400, 'Error message')        // HTTP 400
req.reject`Template literal message`    // same, shorthand
req.error(400, 'msg', 'in/FieldName')  // with field path for Fiori error highlighting
```

### CQL (CAP Query Language) — use instead of raw SQL
```javascript
// SELECT
const incidents = await SELECT.from(Incidents)
const one       = await SELECT.one(Incidents).where({ ID: id })
const one       = await SELECT.one(1).from(req.subject).where`status.code = 'C'`

// SELECT with expand / columns
const result = await SELECT.from(Incidents).columns('title','status_code')
const result = await SELECT.from(Incidents).where({ customer_ID: cid })

// UPDATE
await UPDATE(Incidents, id).with({ status_code: 'C' })
await UPDATE(req.subject).with({ urgency_code: 'H' })
await UPDATE(Travel.drafts, uuid).set`GreenFee = round(BookingFee * 0.1, 0)`

// INSERT
await INSERT.into(Incidents).entries({ title: '...', customer_ID: '...' })

// DELETE
await DELETE.from(Incidents).where({ ID: id })
```

---

## Draft Handling
CAP generates draft APIs automatically when `@odata.draft.enabled` is set in annotations.
Access draft tables in handlers:
```javascript
const { Travel } = this.entities
// Draft table reference
await SELECT.one.from(Travel.drafts).where({ TravelUUID: id })
await UPDATE(Travel.drafts, uuid).set`TotalPrice = ...`
```

Draft events: `'NEW'` (draft created), `'SAVE'` (draft activated), `'CANCEL'` (draft discarded)

---

## Multiple Services Pattern
Separate services by user role — each with minimal exposure:
```
srv/
  processor-service.cds   // ProcessorService — support staff, works on incidents
  processor-service.js
  admin-service.cds       // AdminService @(requires:'admin') — manage customers
```

No `.js` needed if no custom logic (CAP handles CRUD automatically).

---

## Dev-only server.js
For local development mocking only — do NOT put business logic here:
```javascript
// srv/server.js
const cds = require('@sap/cds')
if (cds.env.profiles.includes('development')) {
  const { alice, bob } = cds.requires.auth.users
  alice.roles = ['admin', 'support']
  bob.roles   = ['support']
}
```

---

## package.json — auth config for dev/prod
```json
{
  "cds": {
    "requires": {
      "[development]": {
        "auth": {
          "kind": "mocked-auth",
          "users": {
            "alice": { "roles": ["admin", "support"] },
            "bob":   { "roles": ["support"] }
          }
        }
      },
      "[production]": {
        "auth": { "kind": "xsuaa" },
        "db":   { "kind": "hana"  }
      }
    }
  }
}
```

---

## Rules
- Always end `init()` with `return super.init()` — skipping this breaks CAP's built-in handlers
- `req.data` is mutable in `before` handlers — set fields directly to enrich payloads
- Use `req.subject` (not `req.data.ID`) to reference the entity in SELECT/UPDATE — handles both active & draft
- Never `throw` in handlers — use `req.reject()` so CAP formats OData error responses correctly
- `@cds.autoexpose` goes on the *schema entity*, not the service projection
