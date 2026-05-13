# Skill: Viết Custom Handler

> Sử dụng skill này khi viết business logic trong handler file (`srv/<service-name>.js`).

---

## File Convention

- File handler cùng tên service definition: `sales-service.cds` → `sales-service.js`
- Đặt trong folder `srv/`

## Cấu trúc Handler cơ bản

```javascript
const cds = require('@sap/cds');

module.exports = class SalesService extends cds.ApplicationService {

    init() {
        const { SalesOrders, Products } = this.entities;

        // === VALIDATION (before) ===
        this.before('CREATE', SalesOrders, this.validateSalesOrder);
        this.before('UPDATE', SalesOrders, this.validateSalesOrder);

        // === ENRICHMENT (after) ===
        this.after('READ', SalesOrders, this.enrichSalesOrder);

        // === CUSTOM ACTION (on) ===
        this.on('confirmOrder', this.onConfirmOrder);

        return super.init();
    }

    // --- Validation ---
    async validateSalesOrder(req) {
        const { totalAmount, customer_ID } = req.data;

        if (totalAmount != null && totalAmount <= 0) {
            req.error(400, 'Total amount must be greater than 0', 'totalAmount');
        }

        if (!customer_ID) {
            req.error(400, 'Customer is required', 'customer_ID');
        }
    }

    // --- Enrichment ---
    async enrichSalesOrder(results, req) {
        // Xử lý cả single result và array
        const orders = Array.isArray(results) ? results : [results];
        for (const order of orders) {
            if (order.status === 'draft') {
                order.statusText = 'Nháp';
            }
        }
    }

    // --- Custom Action ---
    async onConfirmOrder(req) {
        const { ID } = req.params[0];
        const db = await cds.connect.to('db');
        const { SalesOrders } = db.entities;

        const order = await SELECT.one.from(SalesOrders).where({ ID });
        if (!order) {
            return req.error(404, `Order ${ID} not found`);
        }
        if (order.status !== 'draft') {
            return req.error(400, 'Only draft orders can be confirmed');
        }

        await UPDATE(SalesOrders).set({ status: 'confirmed' }).where({ ID });
        return { message: 'Order confirmed successfully' };
    }
};
```

## Khi nào dùng before / after / on

| Event | Dùng khi | Ví dụ |
|-------|----------|-------|
| `before` | Validate, check điều kiện, chặn trước khi lưu | Check price > 0, check quyền |
| `after` | Enrichment, tính toán thêm sau khi đọc/ghi | Thêm computed field, format data |
| `on` | Override xử lý mặc định, custom action/function | confirmOrder, calculateTotal |

## Error Handling

```javascript
// ✅ Đúng — dùng req.error() với HTTP status code
req.error(400, 'Validation failed: price must be positive', 'price');
req.error(404, `Entity with ID ${id} not found`);
req.error(409, 'Concurrent modification detected');

// ❌ Sai — không throw trực tiếp
throw new Error('Something went wrong');
```

- Luôn kèm **field name** (tham số thứ 3) khi validation lỗi từng field
- Có thể gọi `req.error()` nhiều lần → CAP tự gộp thành danh sách lỗi

## Truy vấn Database (CQL)

```javascript
// SELECT
const order = await SELECT.one.from(SalesOrders).where({ ID });
const orders = await SELECT.from(SalesOrders).where({ status: 'active' });

// INSERT
await INSERT.into(SalesOrders).entries({ orderNumber: 'SO-001', status: 'draft' });

// UPDATE
await UPDATE(SalesOrders).set({ status: 'closed' }).where({ ID });

// DELETE
await DELETE.from(SalesOrders).where({ ID });
```

## Checklist trước khi hoàn tất

- [ ] Handler class extends `cds.ApplicationService`
- [ ] Đã gọi `return super.init()` ở cuối `init()`
- [ ] Validation dùng `req.error()` chứ không phải throw
- [ ] Error message rõ ràng, có field name khi validation
- [ ] before cho validation, after cho enrichment, on cho custom action
