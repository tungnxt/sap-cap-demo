# SAP CAP — Project Folder Structure & File Meanings

## Purpose
Reference for the exact folder layout of a CAP + Fiori Elements project (Node.js).
Derived from real analysis of `incidents-app` (simple/best-practice) and `cap-sflight` (advanced/production).
Use this before scaffolding any new CAP project to place every file in the right location.

---

## Canonical Tree — incidents-app (simple, start here)

```
<project-root>/
│
├── package.json                  ← Root project config: cds.requires, scripts, sapux, dependencies
├── cds-plugin.js                 ← [DEV ONLY] Mounts Fiori webapp into CAP Express server (no App Router needed)
├── .cdsrc.json                   ← CDS config overrides (usually empty {}; use package.json "cds" section instead)
├── readme.md
│
├── db/                           ← DATABASE LAYER — schema + seed data (no runtime logic here)
│   ├── schema.cds                ← Entity definitions, types, relationships — THE single source of truth for data model
│   └── data/                     ← CSV seed data (loaded by `cds watch` / `cds deploy --with-mocks`)
│       ├── <ns>-<Entity>.csv     ← Naming: <full-namespace>-<EntityName>.csv  e.g. sap.capire.incidents-Customers.csv
│       ├── <ns>-<Entity>.texts.csv  ← i18n texts for CodeList entities (if multi-language)
│       └── <ns>-<Entity>_<composition>.csv  ← Inline composition data e.g. Incidents.conversation.csv
│
├── srv/                          ← SERVICE LAYER — what is exposed and how it behaves
│   ├── <name>-service.cds        ← Service definition: which entities exposed, roles, actions
│   ├── <name>-service.js         ← Custom handlers for the service (same base name = auto-loaded by CAP)
│   ├── admin-service.cds         ← Separate service for admin role (no .js if no custom logic needed)
│   └── server.js                 ← [DEV ONLY] Mock user setup, dev-only bootstrapping — NOT business logic
│
├── app/                          ← UI LAYER — Fiori annotations + webapp assets
│   ├── services.cds              ← REQUIRED aggregator: `using from './<appname>/annotations'` for every app
│   └── <appname>/                ← One sub-folder per Fiori app (can have multiple apps in one CAP project)
│       ├── annotations.cds       ← All Fiori UI annotations for this app (LineItem, Facets, ValueHelp, etc.)
│       ├── package.json          ← UI5 app package (name, sapux:true, ui5 devDependencies)
│       ├── ui5.yaml              ← UI5 tooling config: framework version, middleware proxy to CAP backend
│       └── webapp/               ← Standard SAPUI5 app structure
│           ├── manifest.json     ← App descriptor: OData source, routing (ListReport→ObjectPage), table config
│           ├── Component.js      ← UIComponent bootstrap — minimal boilerplate, rarely modified
│           ├── index.html        ← Local dev entry point (not deployed to production)
│           ├── xs-app.json       ← App Router routing rules (only needed for BTP deployment)
│           ├── i18n/
│           │   └── i18n.properties  ← Label strings referenced as '{i18n>KeyName}' in annotations
│           └── test/             ← OPA5 integration tests
│               ├── flpSandbox.html
│               ├── testsuite.qunit.html
│               └── integration/
│                   ├── FirstJourney.js        ← Test scenario (what the user does)
│                   └── pages/
│                       ├── IncidentsList.js   ← Page object for List Report
│                       └── IncidentsObjectPage.js  ← Page object for Object Page
│
├── test/                         ← BACKEND TESTS — CAP service-level tests (not UI)
│   ├── basics.test.js            ← Smoke tests: entity count, OData endpoint checks
│   ├── drafts.test.js            ← Draft choreography: NEW→PATCH→draftActivate flow
│   ├── change-tracking.test.js   ← Plugin-specific tests
│   ├── audit-log.test.js
│   ├── attachments.test.js
│   ├── messaging.test.js
│   ├── remote-service.test.js
│   └── *.http                    ← HTTP request files for manual testing in VS Code REST Client
│
├── xmpls/                        ← OPT-IN PLUGIN EXAMPLES — copy to srv/ to activate each feature
│   ├── readme.md                 ← Instructions: npm add + cp commands for each plugin
│   ├── attachments.cds           ← @cap-js/attachments: extend Incidents with file upload
│   ├── change-tracking.cds       ← @cap-js/change-tracking: @changelog annotations
│   ├── authorizations.cds        ← @(requires:'support') on service
│   ├── data-privacy.cds          ← @cap-js/audit-logging: @PersonalData annotations
│   ├── alert-notifications.js    ← @cap-js/notifications: push notifications on events
│   ├── notification-types.json   ← Notification type registry
│   ├── processor-service.cds     ← Extended service definition used by xmpls
│   ├── messaging/                ← Event-based integration pattern
│   └── remote-service/           ← OData remote service consumption pattern
│
├── _i18n/                        ← ROOT-LEVEL i18n (shared across all services, not app-specific)
│   └── i18n.properties           ← Labels used in srv/*.cds annotations (e.g. @title on entity)
│
└── .claude/                      ← Claude Code skill reference files (this folder)
    ├── README.md
    ├── 01-sap-cap-schema.md
    ├── 02-sap-cap-service.md
    ├── 03-sap-fiori-annotations.md
    ├── 04-sap-fiori-manifest.md
    └── 05-sap-cap-project-structure.md
```

---

## Extended Tree — cap-sflight (advanced, add these when needed)

```
<project-root>/
│
├── tsconfig.json                 ← TypeScript config for srv/**/*.ts (target ES2022, #cds-models/* paths)
├── mta.yaml                      ← MTA deployment descriptor for BTP Cloud Foundry (modules: srv, db-deployer, approuter)
├── mta-java.yaml                 ← MTA variant for Java backend
├── eslint.config.js              ← ESLint flat config
│
├── db/
│   ├── schema.cds                ← Main entities
│   ├── master-data.cds           ← Read-only reference/lookup data (Airlines, Airports, Passengers)
│   │                               Uses `@cds.autoexpose @readonly aspect MasterData {}` pattern
│   ├── common.cds                ← Extend sap.common.* types, define custom aspects (e.g. custom.managed)
│   └── data/ ...
│
├── srv/
│   ├── travel-service.cds        ← Service definition
│   ├── travel-service.ts         ← TypeScript handler (instead of .js)
│   └── analytics-service.cds    ← Separate read-only projection for Analytical List Page
│
├── app/
│   ├── services.cds              ← Aggregator
│   ├── common.cds                ← App-wide annotation tweaks (UUID hidden, Currency scale)
│   ├── labels.cds                ← @title + @Common.Text for all fields across all apps
│   ├── value-helps.cds           ← @Common.ValueList annotations extracted to dedicated file
│   │
│   ├── <app1>/                   ← First Fiori app (List Report + Object Page)
│   │   ├── annotations.cds       ← UI.LineItem, Facets, SelectionFields for this app
│   │   ├── capabilities.cds      ← @Capabilities restrictions per app
│   │   ├── field-control.cds     ← @FieldControl for dynamic editability
│   │   ├── layouts.cds           ← UI.PresentationVariant, grouping, sort order
│   │   ├── ui5.yaml
│   │   ├── package.json
│   │   └── webapp/
│   │       ├── manifest.json
│   │       ├── Component.ts      ← TypeScript Component (instead of .js)
│   │       ├── ext/              ← Controller extensions + XML fragments (custom sections)
│   │       │   ├── controller/
│   │       │   │   └── ObjectPageExtension.controller.ts
│   │       │   └── fragment/
│   │       │       ├── CustomSection.fragment.xml
│   │       │       └── CustomSection.ts
│   │       └── changes/          ← UI Adaptation changes (flexibility)
│   │           ├── changes-bundle.json
│   │           └── flexibility-bundle.json
│   │
│   └── <app2>/                   ← Second Fiori app (Analytical List Page — different template)
│       └── ...
│
├── @cds-models/                  ← AUTO-GENERATED by cds-typer — do NOT edit manually
│   └── ...                       ← TypeScript types for all CDS entities — import as `import { Travel } from '#cds-models/TravelService'`
│
├── gen/                          ← AUTO-GENERATED by `cds build` — do NOT edit or commit
│   ├── srv/                      ← Compiled server module (for CF deployment)
│   └── db/                       ← Compiled HANA artifacts (.hdbtable, .hdbview)
│
└── .github/
    ├── workflows/
    │   ├── node.js.yml           ← CI: install + test on push
    │   └── deploy-btp.yml        ← CD: deploy to BTP on merge to main
    └── deployment/
        └── kyma/                 ← Kyma-specific deploy scripts
```

---

## File Purpose Quick Reference

| File | Layer | Purpose | Required? |
|---|---|---|---|
| `package.json` | Root | Dependencies, `cds.requires` config, `scripts`, `sapux` array | ✅ Yes |
| `db/schema.cds` | DB | All entity definitions — start here | ✅ Yes |
| `db/data/*.csv` | DB | Seed data for `cds watch` / `cds deploy` | ✅ For dev |
| `srv/*-service.cds` | Service | Expose entities, declare roles + actions | ✅ Yes |
| `srv/*-service.js` | Service | Custom before/on/after handlers | Only if custom logic |
| `srv/server.js` | Service | Dev-only mock user setup | ❌ Dev only |
| `app/services.cds` | UI | Aggregator — `using from` all annotation files | ✅ Yes |
| `app/*/annotations.cds` | UI | All Fiori UI annotations for one app | ✅ Yes |
| `app/*/ui5.yaml` | UI | UI5 tooling + middleware proxy config | ✅ Yes |
| `app/*/webapp/manifest.json` | UI | OData source + routing + table settings | ✅ Yes |
| `app/*/webapp/Component.js` | UI | UIComponent bootstrap boilerplate | ✅ Yes |
| `app/*/webapp/index.html` | UI | Dev entry point | ✅ For dev |
| `app/*/webapp/xs-app.json` | UI | App Router routes (BTP deploy only) | BTP only |
| `app/*/webapp/i18n/i18n.properties` | UI | Label strings for `{i18n>Key}` references | ✅ Yes |
| `cds-plugin.js` | Root | Mount webapp into CAP server locally | ❌ Dev only |
| `_i18n/i18n.properties` | Root | Service-level labels (entity/field titles) | Optional |
| `tsconfig.json` | Root | TypeScript compiler config (only if using TS) | TS only |
| `mta.yaml` | Root | BTP Cloud Foundry deployment descriptor | BTP only |
| `@cds-models/` | Root | Auto-generated TS types (do not edit) | TS only |
| `gen/` | Root | Build output (do not commit) | Auto |
| `xmpls/` | Root | Opt-in plugin examples to copy into srv/ | Reference |
| `.claude/` | Root | Claude Code skill files | This project |

---

## CAP Auto-Discovery Rules
CAP automatically finds and loads files based on location — no explicit import needed in most cases:

| File pattern | What CAP does |
|---|---|
| `db/**/*.cds` | Compiles to DB schema (SQLite dev / HANA prod) |
| `srv/**/*.cds` | Registers as OData service endpoint |
| `srv/<name>.js` next to `srv/<name>.cds` | Auto-loads as handler for that service |
| `app/**/*.cds` | Adds UI annotations to service metadata |
| `app/services.cds` | Entry point for all app CDS (must `using from` sub-files) |
| `db/data/<ns>-<Entity>.csv` | Auto-seeded on `cds watch` / `cds deploy --with-mocks` |

---

## CSV Naming Convention
```
<full.namespace>-<EntityName>.csv
<full.namespace>-<EntityName>.texts.csv        ← i18n texts for CodeList
<full.namespace>-<EntityName>_<field>.csv      ← Inline composition child table
```
Examples from incidents-app:
```
sap.capire.incidents-Customers.csv
sap.capire.incidents-Incidents.csv
sap.capire.incidents-Incidents.conversation.csv   ← inline Composition field named 'conversation'
sap.capire.incidents-Status.csv
sap.capire.incidents-Urgency.csv
sap.capire.incidents-Addresses.csv
```

---

## package.json "cds" section — key config
```json
{
  "cds": {
    "requires": {
      "db": { "kind": "sql" },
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
        "db":   { "kind": "hana" },
        "auth": { "kind": "xsuaa" }
      }
    }
  },
  "sapux": ["app/incidents"],   ← tells SAP Fiori Tools which folders are Fiori apps
  "scripts": {
    "watch": "cds watch",       ← local dev with hot reload
    "start": "cds-serve"        ← production start
  }
}
```

---

## .gitignore — what to exclude
```
gen/            ← build output
@cds-models/    ← auto-generated TS types
node_modules/
*.db
*.sqlite
*.mtar
default-*.json  ← BTP service binding secrets
.cdsrc-private.json  ← local secret overrides
```

---

## Annotation Splitting Pattern (advanced — sflight style)
When `annotations.cds` gets large, split by concern into separate files in the app folder:

| File | Contains |
|---|---|
| `annotations.cds` | `UI.LineItem`, `UI.Facets`, `UI.FieldGroup`, `UI.HeaderInfo`, `UI.SelectionFields` |
| `labels.cds` | All `@title`, `@Common.Text`, `@Common.Label` for fields |
| `value-helps.cds` | All `@Common.ValueList`, `@Common.ValueListWithFixedValues` |
| `capabilities.cds` | `@Capabilities.FilterRestrictions`, `@Capabilities.SortRestrictions` |
| `field-control.cds` | `@FieldControl` for dynamic read-only/hidden |
| `layouts.cds` | `@UI.PresentationVariant`, `@UI.SelectionVariant` |

All files must be referenced in `app/services.cds`:
```cds
using from './travel_processor/annotations';
using from './travel_processor/labels';
using from './travel_processor/value-helps';
using from './travel_processor/capabilities';
```

---

## Rules
- Never put business logic in `server.js` — dev mock only
- Never commit `gen/`, `@cds-models/`, `*.db`, `node_modules/`
- `app/services.cds` must `using from` every annotations file — orphan CDS files are ignored
- One `.js` handler file per `.cds` service file — same base name, CAP auto-pairs them
- `sapux` array in `package.json` must list every `app/<name>` folder for SAP tools to recognize them
- `_i18n/` at root = service-level labels; `app/*/webapp/i18n/` = UI labels — both needed
- `db/data/` CSVs use `_` suffix for FK fields: `customer_ID`, `status_code`, `urgency_code`
