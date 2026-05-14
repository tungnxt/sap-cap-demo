# CAP + Fiori Elements — Claude Code Reference Skills

Skills cho Claude Code để generate SAP CAP + Fiori Elements apps.
Dựa trên phân tích thực tế của `cap-sflight` và `incidents-app`.

## How to use
Trong CLAUDE.md của repo, add:
```
Always reference .claude/ skill files before generating CAP or Fiori code.
Read .claude/README.md first, then the relevant skill file for each task.
```

## Skill Index — đọc theo thứ tự khi build app mới

| # | File | Covers | Read when |
|---|---|---|---|
| 00 | `05-sap-cap-project-structure.md` | Cây thư mục, ý nghĩa từng file, auto-discovery rules, CSV naming | Bắt đầu project mới / không biết file nào đặt ở đâu |
| 01 | `01-sap-cap-schema.md` | CDS entities, mixins, relationships, CodeList, custom types | Viết `db/schema.cds` |
| 02 | `02-sap-cap-service.md` | Service definition, event hooks, CQL, auth, draft | Viết `srv/*.cds` + `srv/*.js` |
| 03 | `03-sap-fiori-annotations.md` | UI.LineItem, Facets, ValueHelp, Criticality, TextArrangement, draft | Viết `app/*/annotations.cds` |
| 04 | `04-sap-fiori-manifest.md` | manifest.json routing, ui5.yaml, xs-app.json, cds-plugin.js | Viết `app/*/webapp/manifest.json` |

## App build order
```
STEP 0 — scaffold folders   → skill 05 (project structure)
STEP 1 — db/schema.cds      → skill 01
STEP 2 — srv/*-service.cds  → skill 02
STEP 3 — srv/*-service.js   → skill 02
STEP 4 — db/data/*.csv      → skill 05 (CSV naming convention)
STEP 5 — app/*/annotations.cds  → skill 03
STEP 6 — app/services.cds       → skill 03
STEP 7 — app/*/webapp/manifest.json → skill 04
STEP 8 — ui5.yaml + cds-plugin.js   → skill 04
STEP 9 — package.json (cds section) → skill 05
```

## Reference apps (cloned từ GitHub)
- `incidents-app` — simple, best practice, plugin ecosystem, dùng làm base
- `cap-sflight`   — advanced, TypeScript, 3-level draft, custom actions, analytics, production deploy

## Key patterns từ incidents-app (dùng nhiều nhất)
- `cuid + managed` mixins trên mọi entity
- `Composition of many { inline }` cho sub-tables — không cần entity riêng
- `ApplicationService extend` + `return super.init()` trong JS handlers
- `@cds.autoexpose` cho side-car entities (Customers auto-exposed qua ProcessorService)
- `@odata.draft.enabled` trên service projection — không phải DB entity
- `Common.ValueList` với `InOut + DisplayOnly` parameters
- `status.criticality` Integer → Fiori semantic color (0/1/2/3)
- `xmpls/` pattern: opt-in plugins bằng `npm add + cp file.cds ./srv/`
- `sapux` array trong package.json → SAP Fiori Tools nhận diện app
- `app/services.cds` PHẢI `using from` mọi annotations file — file orphan bị ignore
