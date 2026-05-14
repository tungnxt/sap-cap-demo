# SAP CAP — Fiori App Wiring (manifest.json + ui5.yaml + cds-plugin)

## Purpose
Connect the Fiori Elements UI to the CAP OData service. Three files do this:
1. `manifest.json` — routing (which Fiori template, which OData entity set)
2. `ui5.yaml` — UI5 tooling config (middleware for local dev)
3. `cds-plugin.js` — mounts the UI into CAP's Express server (dev shortcut, no App Router needed)

---

## Folder Structure
```
app/
  <appname>/
    annotations.cds       ← Fiori annotations (see 03-sap-fiori-annotations.md)
    package.json          ← UI5 app package
    ui5.yaml              ← UI5 tooling config
    webapp/
      manifest.json       ← SAP Fiori app descriptor (MOST IMPORTANT FILE)
      Component.js        ← UIComponent bootstrap (minimal, usually unchanged)
      index.html          ← Local dev entry point
      i18n/
        i18n.properties   ← Label strings
      xs-app.json         ← App Router routing (for BTP deployment)
```

---

## manifest.json — minimal List Report + Object Page

```json
{
  "_version": "1.65.0",
  "sap.app": {
    "id": "com.mycompany.myapp.incidents",
    "type": "application",
    "title": "{{appTitle}}",
    "description": "{{appDescription}}",
    "dataSources": {
      "mainService": {
        "uri": "/odata/v4/processor/",
        "type": "OData",
        "settings": { "odataVersion": "4.0" }
      }
    }
  },
  "sap.ui5": {
    "dependencies": {
      "libs": {
        "sap.fe.templates": {}
      }
    },
    "models": {
      "": {
        "dataSource": "mainService",
        "settings": { "synchronizationMode": "None", "operationMode": "Server" }
      },
      "i18n": {
        "type": "sap.ui.model.resource.ResourceModel",
        "settings": { "bundleName": "com.mycompany.myapp.incidents.i18n.i18n" }
      }
    },
    "routing": {
      "routes": [
        {
          "pattern": ":?query:",
          "name": "IncidentsList",
          "target": "IncidentsList"
        },
        {
          "pattern": "Incidents({key}):?query:",
          "name": "IncidentsObjectPage",
          "target": "IncidentsObjectPage"
        }
      ],
      "targets": {
        "IncidentsList": {
          "type": "Component",
          "id": "IncidentsList",
          "name": "sap.fe.templates.ListReport",
          "options": {
            "settings": {
              "entitySet": "Incidents",
              "variantManagement": "Page",
              "initialLoad": "Enabled",
              "navigation": {
                "Incidents": { "detail": { "route": "IncidentsObjectPage" } }
              },
              "controlConfiguration": {
                "@com.sap.vocabularies.UI.v1.LineItem": {
                  "tableSettings": { "type": "ResponsiveTable" }
                }
              }
            }
          }
        },
        "IncidentsObjectPage": {
          "type": "Component",
          "id": "IncidentsObjectPage",
          "name": "sap.fe.templates.ObjectPage",
          "options": {
            "settings": {
              "entitySet": "Incidents",
              "editableHeaderContent": false,
              "navigation": {},
              "controlConfiguration": {
                "conversation/@com.sap.vocabularies.UI.v1.LineItem#Conversation": {
                  "tableSettings": {
                    "type": "ResponsiveTable",
                    "creationMode": { "name": "Inline" }
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}
```

### Key manifest settings explained

| Setting | Value | Effect |
|---|---|---|
| `dataSources.mainService.uri` | `/odata/v4/<servicePath>/` | Must match `@(path:'...')` in service CDS, or default CAP path |
| `entitySet` | `"Incidents"` | Must match entity name in service definition |
| `variantManagement` | `"Page"` | Saves filter/sort variants per user per page |
| `initialLoad` | `"Enabled"` | Auto-loads data when List Report opens |
| `editableHeaderContent` | `false` | Header fields are read-only in edit mode |
| `tableSettings.type` | `"ResponsiveTable"` | Use `"GridTable"` for dense data |
| `creationMode.name` | `"Inline"` | New sub-table rows created inline (no dialog) |

### 3-level navigation (e.g. Travel → Booking → BookingSupplement)
Add extra route + target:
```json
{
  "pattern": "Travel({key})/to_Booking({key2}):?query:",
  "name": "BookingObjectPage",
  "target": "BookingObjectPage"
}
```
And reference it in the parent target's `navigation` setting.

---

## ui5.yaml
```yaml
specVersion: "3.0"
metadata:
  name: com.mycompany.myapp.incidents
type: application
framework:
  name: SAPUI5
  version: "1.120.0"
  libraries:
    - name: sap.fe.templates
    - name: sap.ui.core
    - name: sap.m
server:
  customMiddleware:
    - name: ui5-middleware-simpleproxy
      afterMiddleware: compression
      configuration:
        baseUri: "http://localhost:4004"
```

---

## app/<appname>/package.json
```json
{
  "name": "incidents",
  "version": "0.0.1",
  "private": true,
  "sapux": true,
  "dependencies": {},
  "devDependencies": {
    "@ui5/cli": "^3"
  },
  "scripts": {
    "start": "ui5 serve"
  }
}
```

---

## cds-plugin.js — mount UI into CAP server (local dev, no App Router)
Place at **project root** (same level as `package.json`):
```javascript
const cds = require('@sap/cds')
cds.once('bootstrap', app => {
  // Serve Fiori app at /incidents/app path
  app.serve('/incidents/app').from(__dirname, '/app/incidents/webapp')
})
```
After this, opening `http://localhost:4004/incidents/app/index.html` serves the Fiori app.

---

## xs-app.json (for BTP App Router deployment)
```json
{
  "welcomeFile": "/app/incidents/webapp/index.html",
  "authenticationMethod": "route",
  "routes": [
    {
      "source": "^/odata/v4/(.*)$",
      "target": "/odata/v4/$1",
      "destination": "srv-api",
      "authenticationType": "xsuaa"
    },
    {
      "source": "^/(.*)$",
      "target": "$1",
      "authenticationType": "xsuaa"
    }
  ]
}
```

---

## OData service path reference

CAP auto-generates paths based on service name. Override with `@(path:'...')`:

| Service CDS | Default path | Custom path |
|---|---|---|
| `service ProcessorService` | `/odata/v4/processor` | set `@(path:'/processor')` |
| `service AdminService` | `/odata/v4/admin` | — |
| `service TravelService @(path:'/processor')` | `/odata/v4/processor` | — |

In `manifest.json` → `dataSources.mainService.uri` must end with `/`.

---

## app/services.cds — required aggregator
```cds
// app/services.cds — must exist to make CAP pick up all app annotations
using from './incidents/annotations';
// add more lines if multiple apps:
// using from './travels/annotations';
```

---

## Rules
- `entitySet` in manifest must exactly match the entity name in the service `.cds` file
- OData URI must end with `/` (e.g. `/odata/v4/processor/`)
- `cds-plugin.js` is for local dev only — in production use App Router + `xs-app.json`
- Sub-table `controlConfiguration` key = full OData annotation path including `#qualifier`
- `app/services.cds` must `using from` every annotations file — CAP won't pick up orphan files
- `sapux: true` in `package.json` makes SAP Fiori Tools recognize the app in VS Code
