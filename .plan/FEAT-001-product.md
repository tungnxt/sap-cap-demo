# FEAT-001: Product Management

> **Module:** sap-cap-demo  
> **Author:** TungNX37 (via Cowork)  
> **Date:** 2026-05-12  

---

## Part A — Analysis (Phan tich yeu cau)

### Requirement Summary
Tao entity Product cho module demo. Product la master data co ban, cho phep CRUD va quan ly danh muc san pham.

### Entities & Fields

| Entity   | Field        | Type           | Note                              |
|----------|-------------|----------------|-----------------------------------|
| Product  | productName | String(100)    | Required                          |
| Product  | description | String(500)    | Optional                          |
| Product  | price       | Decimal(10,2)  | Required, > 0                     |
| Product  | currency    | String(3)      | Default 'VND'                     |
| Product  | category    | Association     | to Category                       |
| Product  | status      | String(1)      | A=Active, I=Inactive. Default 'A' |
| Category | name        | String(100)    | Required                          |
| Category | description | String(500)    | Optional                          |

### Business Rules
1. `price` phai > 0, khong cho tao/sua voi gia <= 0
2. `productName` la required, khong cho de trong
3. `status` chi nhan 2 gia tri: 'A' hoac 'I'

### Edge Cases
- Xoa Category dang co Product tham chieu → chan, tra loi loi
- Price = 0 hoac am → reject

### Dependencies
- Khong co dependency voi module khac (day la demo doc lap)

---

## Part B — Technical Plan (Thiet ke ky thuat)

### Files can tao

| # | File                          | Action |
|---|-------------------------------|--------|
| 1 | `db/schema.cds`              | Create |
| 2 | `srv/cat-service.cds`        | Create |
| 3 | `srv/cat-service.js`         | Create |
| 4 | `db/data/sap.cap.demo-Products.csv`  | Create |
| 5 | `db/data/sap.cap.demo-Categories.csv` | Create |
| 6 | `test/cat-service.test.js`   | Create |

### CDS Entity Design

```cds
namespace sap.cap.demo;

using { cuid, managed } from '@sap/cds/common';

entity Products : cuid, managed {
  productName : String(100) @mandatory;
  description : String(500);
  price       : Decimal(10,2);
  currency    : String(3) default 'VND';
  category    : Association to Categories;
  status      : String(1) default 'A';
}

entity Categories : cuid, managed {
  name        : String(100) @mandatory;
  description : String(500);
  products    : Association to many Products on products.category = $self;
}
```

### Service Definition

```cds
using sap.cap.demo from '../db/schema';

service CatalogService {
  entity Products as projection on demo.Products;
  entity Categories as projection on demo.Categories;
}
```

### Handler Logic

- **before CREATE/UPDATE `Products`:** validate price > 0, productName not empty, status in ('A','I')
- **after READ `Products`:** (none for now)

### Test Cases
1. CREATE Product thanh cong voi du lieu hop le
2. CREATE Product fail khi price <= 0
3. CREATE Product fail khi productName rong
4. READ danh sach Products
5. READ Products voi expand category

---

## Part C — Coding Instructions (Lenh cho Claude Code)

### Step 1: Tao CDS entities
- Tao file `db/schema.cds` voi 2 entity Products, Categories theo design o Part B
- Dung aspect `cuid`, `managed`
- Dat namespace `sap.cap.demo`

### Step 2: Tao Service
- Tao file `srv/cat-service.cds` — project Products va Categories
- Service ten `CatalogService`

### Step 3: Tao sample data
- Tao `db/data/sap.cap.demo-Categories.csv` — 3 categories mau
- Tao `db/data/sap.cap.demo-Products.csv` — 5 products mau, gia > 0, status = 'A'

### Step 4: Viet handler
- Tao file `srv/cat-service.js`
- before CREATE/UPDATE: validate price > 0, productName not empty
- Dung pattern tu skill `cap-handler`

### Step 5: Viet unit test
- Tao file `test/cat-service.test.js`
- Test CREATE thanh cong, CREATE fail (price <= 0), READ list
- Dung pattern tu skill `cap-test`

### Step 6: Chay verify
- `cds watch` — kiem tra khong loi
- `npm test` — tat ca test pass
