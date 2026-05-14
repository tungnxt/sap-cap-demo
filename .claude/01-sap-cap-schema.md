# SAP CAP — CDS Schema Design

## Purpose
Define database entities using CDS (Core Data Services). This is the single source of truth for data model, types, relationships, and constraints. Always start here before writing services or annotations.

## File location
`db/schema.cds`

---

## Namespace & Imports

```cds
namespace com.<company>.<project>;

using { cuid, managed, sap.common.CodeList } from '@sap/cds/common';
```

**Mixins (free fields):**
- `cuid`    → `key ID : UUID` auto-generated on CREATE
- `managed` → `createdAt, createdBy, modifiedAt, modifiedBy` auto-filled by CAP runtime
- `CodeList`→ `name, descr` with i18n; use for dropdown/status entities

---

## Entity Patterns

### Root Entity — main business object
```cds
entity Incidents : cuid, managed {
  customer     : Association to Customers;
  title        : String  @title: 'Title';
  urgency      : Association to Urgency  default 'M';
  status       : Association to Status   default 'N';
  conversation : Composition of many {      // inline child — no separate entity needed
    key ID     : UUID;
    timestamp  : type of managed:createdAt; // reuse type from managed mixin
    author     : type of managed:createdBy;
    message    : String;
  };
}
```

### Related Entity — independent lifecycle, referenced by root
```cds
entity Customers : managed {
  key ID       : String;                    // String key when ID from external system
  firstName    : String;
  lastName     : String;
  name         : String = trim(firstName ||' '|| lastName); // computed virtual, not stored
  email        : EMailAddress;              // custom type defined below
  phone        : PhoneNumber;
  creditCardNo : String(16) @assert.format: '^[1-9]\d{15}$'; // server-side regex
  addresses    : Composition of many Addresses on addresses.customer = $self;
  incidents    : Association to many Incidents on incidents.customer = $self;
}

entity Addresses : cuid, managed {
  customer      : Association to Customers;
  city          : String;
  postCode      : String;
  streetAddress : String;
}
```

### CodeList Entity — status/type dropdowns
```cds
entity Status : CodeList {
  key code : String enum {
    new        = 'N';
    assigned   = 'A';
    in_process = 'I';
    on_hold    = 'H';
    resolved   = 'R';
    closed     = 'C';
  };
  criticality : Integer; // Fiori semantic color: 0=neutral 1=red 2=yellow 3=green
}

entity Urgency : CodeList {
  key code : String enum {
    high   = 'H';
    medium = 'M';
    low    = 'L';
  };
}
```

---

## Relationship Decision Table

| Scenario | Syntax | Notes |
|---|---|---|
| Parent owns child (delete cascades) | `Composition of many Child on Child.parent = $self` | Child cannot exist without parent |
| Anonymous child (simple sub-list) | `Composition of many { key ID: UUID; f: T; }` | Generates `<Entity>_<field>` table in DB |
| Reference to master data | `Association to MasterEntity` | FK only, no cascade |
| Back-navigation link | `Association to many X on X.ref = $self` | Navigation only, no DB column |

---

## Custom Types
```cds
// Define at bottom of schema.cds
type EMailAddress : String;
type PhoneNumber  : String;
type Percentage   : Integer @assert.range: [1, 100];
```

---

## Field Annotations Quick Reference

| Annotation | Effect |
|---|---|
| `@mandatory` | OData validates not-null before persist |
| `@readonly` | Client cannot write; server sets it |
| `@Core.Computed` | Excluded from CREATE/UPDATE payloads |
| `@assert.format: 'regex'` | Server-side regex on CREATE/UPDATE |
| `@assert.range: [min,max]` | Server-side range check |
| `@title: 'Label'` | Default Fiori label when no annotation overrides |

---

## Extend Pattern (add fields without modifying original)
```cds
// In a separate file or at end of schema.cds
extend entity Travel with {
  GoGreen      : Boolean default false;
  GreenFee     : Decimal(16,3) @Core.Computed @readonly;
  TreesPlanted : Integer       @Core.Computed @readonly;
}
```

---

## Sample Data Files
- Location: `db/data/`
- Naming: `<namespace>-<EntityName>.csv`
- Example: `sap.capire.incidents-Customers.csv`
- FK columns use `_` suffix: `customer_ID`, `status_code`, `urgency_code`
- CodeList entities also need: `sap.capire.incidents-Status.csv`, `sap.capire.incidents-Urgency.csv`

---

## Rules
- Use `cuid` (UUID) for PKs on entities created by users — never auto-increment Integer for concurrent creation
- Never manually set `managed` fields (createdAt etc.) in event handlers
- Inline `Composition of many { ... }` → DB table named `<Namespace_Entity>_<fieldName>`
- `CodeList` with multi-language needs a `.texts.csv` file (e.g. `Status.texts.csv`)
- `default` on an Association sets the FK code value, e.g. `default 'M'` sets `urgency_code = 'M'`
