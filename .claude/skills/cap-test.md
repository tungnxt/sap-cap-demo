# Skill: Viết Unit Test

> Sử dụng skill này khi viết test cho CAP service. Test file đặt trong `test/`.

---

## File Convention

- File test: `test/<service-name>.test.js`
- Dùng framework: **Jest** hoặc **cds.test** (built-in)
- Chạy test: `npm test` hoặc `npx jest`

## Setup package.json

```json
{
  "scripts": {
    "test": "npx jest --silent"
  },
  "devDependencies": {
    "@sap/cds-dk": "^7",
    "jest": "^29"
  },
  "jest": {
    "testTimeout": 30000
  }
}
```

## Template Test cơ bản (cds.test)

```javascript
const cds = require('@sap/cds');

describe('SalesService', () => {

    const { GET, POST, PATCH, DELETE, expect } = cds.test(__dirname + '/..');

    // =====================
    // READ tests
    // =====================
    describe('READ', () => {

        it('should return list of SalesOrders', async () => {
            const { status, data } = await GET('/odata/v4/sales/SalesOrders');
            expect(status).to.equal(200);
            expect(data.value).to.be.an('array');
        });

        it('should expand items in SalesOrder', async () => {
            const { data } = await GET('/odata/v4/sales/SalesOrders?$expand=items');
            expect(data.value[0]).to.have.property('items');
        });
    });

    // =====================
    // CREATE tests
    // =====================
    describe('CREATE', () => {

        it('should create a new SalesOrder', async () => {
            const { status, data } = await POST('/odata/v4/sales/SalesOrders', {
                orderNumber: 'SO-TEST-001',
                orderDate: '2026-01-01',
                totalAmount: 100.00,
                status: 'draft'
            });
            expect(status).to.equal(201);
            expect(data).to.have.property('ID');
        });

        it('should reject SalesOrder with negative amount', async () => {
            try {
                await POST('/odata/v4/sales/SalesOrders', {
                    orderNumber: 'SO-TEST-002',
                    totalAmount: -50.00
                });
                expect.fail('Should have thrown error');
            } catch (e) {
                expect(e.response.status).to.equal(400);
            }
        });
    });

    // =====================
    // UPDATE tests
    // =====================
    describe('UPDATE', () => {

        it('should update order status', async () => {
            // Tạo order trước
            const { data: created } = await POST('/odata/v4/sales/SalesOrders', {
                orderNumber: 'SO-TEST-003',
                totalAmount: 200.00,
                status: 'draft'
            });

            // Update
            const { status } = await PATCH(
                `/odata/v4/sales/SalesOrders(${created.ID})`,
                { status: 'active' }
            );
            expect(status).to.equal(200);
        });
    });

    // =====================
    // Custom Action tests
    // =====================
    describe('Actions', () => {

        it('should confirm a draft order', async () => {
            const { data: order } = await POST('/odata/v4/sales/SalesOrders', {
                orderNumber: 'SO-TEST-004',
                totalAmount: 300.00,
                status: 'draft'
            });

            const { status } = await POST(
                `/odata/v4/sales/confirmOrder(ID=${order.ID})`
            );
            expect(status).to.equal(200);
        });

        it('should reject confirming non-draft order', async () => {
            const { data: order } = await POST('/odata/v4/sales/SalesOrders', {
                orderNumber: 'SO-TEST-005',
                totalAmount: 400.00,
                status: 'active'
            });

            try {
                await POST(`/odata/v4/sales/confirmOrder(ID=${order.ID})`);
                expect.fail('Should have thrown error');
            } catch (e) {
                expect(e.response.status).to.equal(400);
            }
        });
    });
});
```

## Patterns cần test

| Loại | Test gì | Ví dụ |
|------|---------|-------|
| Happy path | CRUD hoạt động đúng | Create order thành công |
| Validation | before handler reject dữ liệu sai | Amount âm → 400 |
| Edge case | Dữ liệu biên, null, empty | orderNumber = null |
| Custom Action | Action/Function trả kết quả đúng | confirmOrder → status = confirmed |
| Authorization | Quyền truy cập (nếu có) | User không có role → 403 |

## Sample Data cho Test

Tạo file `test/data/` chứa CSV để seed data test. Hoặc dùng `POST` để tạo data trong test.

## Checklist trước khi hoàn tất

- [ ] Mỗi handler (before/after/on) có ít nhất 1 test case
- [ ] Có test happy path lẫn error path
- [ ] Test chạy pass: `npm test`
- [ ] Timeout đủ lớn (30s) cho CAP bootstrap
- [ ] Không hardcode UUID — tạo data trong test rồi dùng ID trả về
