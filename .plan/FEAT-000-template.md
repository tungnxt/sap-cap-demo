# FEAT-{số}-{tên-ngắn}

> **Module:** [tên module]
> **Tạo bởi:** [Dev/DevLead] via Claude Cowork
> **Ngày:** YYYY-MM-DD
> **Trạng thái:** Draft | Ready for Code | In Progress | Done

---

## Phần A — Analysis (Phân tích yêu cầu)

### A.1 Tóm tắt Requirement

[Mô tả ngắn gọn yêu cầu bằng ngôn ngữ kỹ thuật. Ghi rõ feature này làm gì, cho ai, giải quyết vấn đề gì.]

### A.2 Entities & Fields

| Entity | Field | Type | Ghi chú |
|--------|-------|------|---------|
| SalesOrders | orderNumber | String(20) | @mandatory, unique |
| SalesOrders | customer | Association to BusinessPartners | N:1 |
| SalesOrders | totalAmount | Decimal(15,2) | Computed từ items |
| SalesOrderItems | quantity | Integer | > 0 |
| SalesOrderItems | unitPrice | Decimal(15,2) | > 0 |

### A.3 Business Rules & Validation

1. [Rule 1]: totalAmount = SUM(items.netAmount)
2. [Rule 2]: quantity phải > 0
3. [Rule 3]: Không được xóa order đã confirmed
4. [Rule N]: ...

### A.4 Edge Cases & Error Handling

| Case | Xử lý |
|------|--------|
| Order không có items | Reject với error "Order must have at least 1 item" |
| Customer bị inactive | Warning, cho phép save nhưng không confirm |
| Duplicate orderNumber | Reject 409 Conflict |

### A.5 Dependencies

- Phụ thuộc entity `BusinessPartners` từ module [tên module]
- Cần API endpoint `/odata/v4/sales/` expose ra ngoài
- [Các dependency khác]

---

## Phần B — Technical Plan (Thiết kế kỹ thuật)

### B.1 Danh sách File cần tạo / sửa

| Action | File Path | Mô tả |
|--------|-----------|--------|
| CREATE | `db/schema.cds` | Thêm entity SalesOrders, SalesOrderItems |
| CREATE | `srv/sales-service.cds` | Service definition |
| CREATE | `srv/sales-service.js` | Handler logic |
| CREATE | `srv/annotations/sales-orders.cds` | Fiori annotation |
| CREATE | `db/data/my.project-SalesOrders.csv` | Sample data |
| CREATE | `test/sales-service.test.js` | Unit test |

### B.2 CDS Entity Design

```cds
// [Paste entity design ở đây — đầy đủ fields, types, associations]
```

### B.3 Service Definition

```cds
// [Paste service definition — projections, actions, functions]
```

### B.4 Handler Logic (Pseudo-code)

| Event | Entity | Logic |
|-------|--------|-------|
| before CREATE | SalesOrders | Validate: customer tồn tại, orderNumber unique |
| before UPDATE | SalesOrders | Validate: không sửa order đã closed |
| after READ | SalesOrders | Enrich: tính statusCriticality |
| on confirmOrder | SalesOrders | Check status = draft → update status = confirmed |

### B.5 Test Cases

| # | Test | Expected |
|---|------|----------|
| 1 | Create order hợp lệ | 201, có ID |
| 2 | Create order amount âm | 400 error |
| 3 | Confirm draft order | 200, status = confirmed |
| 4 | Confirm non-draft order | 400 error |
| 5 | Read orders expand items | 200, items array |

---

## Phần C — Coding Instructions (Lệnh cho Claude Code)

> Claude Code: đọc và thực hiện từng step theo thứ tự dưới đây.

### Step 1 — Tạo CDS Entity

Mở `db/schema.cds`, thêm entity theo design ở B.2.
Tham khảo skill `cap-entity.md`. Đảm bảo dùng `cuid`, `managed` aspects.

### Step 2 — Tạo Service Definition

Tạo file `srv/sales-service.cds` theo design ở B.3.
Expose entity qua `projection on`.

### Step 3 — Viết Handler

Tạo file `srv/sales-service.js` theo logic ở B.4.
Tham khảo skill `cap-handler.md`. Dùng `req.error()` cho validation.

### Step 4 — Thêm Fiori Annotation

Tạo file `srv/annotations/sales-orders.cds`.
Tham khảo skill `cap-fiori-anno.md`. Cần: HeaderInfo, LineItem, SelectionFields, Value Help.

### Step 5 — Tạo Sample Data

Tạo CSV trong `db/data/` cho entity chính và items.

### Step 6 — Viết Unit Test

Tạo `test/sales-service.test.js` theo test cases ở B.5.
Tham khảo skill `cap-test.md`. Chạy `npm test` để verify.

### Step 7 — Verify & Commit

- Chạy `cds watch` để test manual
- Chạy `npm test` để chạy unit test
- Fix nếu có lỗi
- Commit với message: `feat(sales-order): add SalesOrder entity with CRUD and validation`
- Cập nhật `CHANGELOG.md`

---

<!--
Lưu ý:
- File này commit vào repo trong folder .plan/
- Đặt tên: FEAT-{số}-{tên-ngắn}.md
- Trạng thái cập nhật khi bắt đầu code và khi hoàn tất
-->
