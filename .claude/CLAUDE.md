# CLAUDE.md — Convention & Rules cho [Tên Module]

> File này do **DevLead** quản lý. Dev chỉ đọc, đề xuất thay đổi qua PR.

---

## 1. Project Context

- **Module:** [tên module, ví dụ: module-sales]
- **Mô tả:** [mô tả ngắn chức năng module]
- **Tech stack:** SAP CAP (Node.js / Java), CDS, OData V4
- **IDE:** SAP Business Application Studio (BAS)
- **Git:** Azure DevOps

---

## 2. Bản đồ Module dự án

| Module | Mô tả | Repo |
|--------|--------|------|
| module-sales | Quản lý đơn hàng, khách hàng | `<repo-url>` |
| module-inventory | Quản lý kho, tồn kho | `<repo-url>` |
| module-finance | Kế toán, thanh toán | `<repo-url>` |

> Khi cần tham khảo module khác: `git clone --depth 1 <repo-url> ./reference/<tên-module>`

---

## 3. Coding Convention

### 3.1 CDS Entity
- Entity name: **PascalCase**, số nhiều (Products, SalesOrders)
- Field name: **camelCase** (productName, createdAt)
- Luôn dùng `managed` aspect (cuid, managed)
- Mỗi entity phải có: `ID` (key), `description` hoặc `name`, `status`
- Association cho quan hệ 1-N, Composition cho quan hệ cha-con (header-item)

### 3.2 Service Definition
- Service name: PascalCase + "Service" (SalesService, InventoryService)
- Dùng `projection on` cho CRUD entities
- Actions/Functions đặt tên động từ (confirmOrder, calculateTotal)

### 3.3 Handler / Custom Logic
- File handler đặt cùng tên service: `sales-service.js`
- Ưu tiên `before` handler cho validation, `after` handler cho enrichment
- Error message rõ ràng, có mã lỗi nếu cần
- Dùng `req.error(400, 'message')` thay vì throw

### 3.4 Naming Convention chung
- File name: **kebab-case** (sales-order.cds, product-service.js)
- Folder: lowercase (db, srv, app, test)
- Test file: `<tên-service>.test.js`

---

## 4. Cấu trúc Folder

```
├── db/
│   ├── schema.cds          ← Entity definitions
│   └── data/               ← CSV sample data
├── srv/
│   ├── <service-name>.cds  ← Service definition
│   └── <service-name>.js   ← Handler logic
├── app/
│   └── <fiori-app>/        ← Fiori Elements app
├── test/
│   └── <service>.test.js   ← Unit tests
├── .claude/
│   ├── CLAUDE.md            ← File này
│   └── skills/              ← Custom skills
├── .plan/                   ← Plan files từ Cowork
├── CHANGELOG.md
└── package.json
```

---

## 5. Git Rules

```
✅ Claude CHỈ được commit ở branch D (development/feature branches)
❌ TUYỆT ĐỐI KHÔNG commit ở branch Q (quality/test)
❌ TUYỆT ĐỐI KHÔNG commit ở branch P (production)
```

- **Semi-auto commit:** Claude tạo commit message → Dev xác nhận → Claude thực hiện
- Claude **PHẢI** hỏi Dev xác nhận trước mỗi lần commit
- Claude **PHẢI** kiểm tra branch hiện tại trước khi commit

### Commit Message Format
- `feat(scope): description` — tính năng mới
- `fix(scope): description` — sửa lỗi
- `test(scope): description` — thêm test
- `refactor(scope): description` — tái cấu trúc
- `docs(scope): description` — cập nhật tài liệu

---

## 6. Version Management

- Dùng **Semantic Versioning**: `vMAJOR.MINOR.PATCH`
- Claude Code tự cập nhật `CHANGELOG.md` mỗi khi commit
- Claude Code đề xuất version → DevLead confirm → tạo tag

---

## 7. Skills có sẵn

Claude sẽ tự đọc các skill trong `.claude/skills/`:

| Skill | File | Mô tả |
|-------|------|--------|
| Tạo CDS Entity | `cap-entity.md` | Convention tạo entity, aspect, association |
| Viết Handler | `cap-handler.md` | Pattern handler, validation, error handling |
| Viết Unit Test | `cap-test.md` | Setup test, mock, assertion patterns |
| Fiori Annotation | `cap-fiori-anno.md` | CDS annotation cho Fiori Elements |

---

## 8. Workflow: Plan → Code

1. Dev/DevLead tạo plan file trong `.plan/` (từ Cowork hoặc tự viết)
2. Claude Code đọc plan → gen code theo instruction
3. Dev review từng bước → xác nhận hoặc điều chỉnh
4. Commit khi hoàn tất (semi-auto)

---

## 9. Known Issues & Workarounds

> DevLead cập nhật khi phát hiện pattern lỗi lặp lại.

| Vấn đề | Workaround |
|--------|------------|
| _(chưa có)_ | _(chưa có)_ |

---

## 10. References

- [SAP CAP Documentation](https://cap.cloud.sap/docs/)
- [CDS Language Reference](https://cap.cloud.sap/docs/cds/)
- [SAP Fiori Elements](https://experience.sap.com/fiori-design-web/)
