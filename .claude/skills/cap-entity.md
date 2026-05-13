# Skill: Tạo CDS Entity

> Sử dụng skill này khi tạo mới hoặc chỉnh sửa CDS entity trong `db/schema.cds`.

---

## Naming Convention

- Entity name: **PascalCase**, số nhiều (Products, SalesOrders, BusinessPartners)
- Field name: **camelCase** (productName, orderDate, totalAmount)
- Enum type: **PascalCase** (Status, Priority, OrderType)

## Required Aspects

Mọi entity đều phải dùng:

```cds
using { cuid, managed } from '@sap/cds/common';
```

- `cuid` → tự sinh field `ID : UUID` làm key
- `managed` → tự sinh `createdAt`, `createdBy`, `modifiedAt`, `modifiedBy`

## Required Fields

Ngoài ID (từ cuid), mỗi entity nên có:
- `name` hoặc `description` (String) — mô tả ngắn
- `status` (String / enum) — trạng thái

## Quan hệ

- **Association** (`to`) cho quan hệ tham chiếu (N → 1):
  ```cds
  customer : Association to BusinessPartners;
  ```
- **Composition** (`of`) cho quan hệ cha-con (header → items):
  ```cds
  items : Composition of many SalesOrderItems on items.parent = $self;
  ```

## Type Definition

Dùng custom type cho các field dùng lại nhiều:

```cds
type Amount  : Decimal(15, 2);
type Status  : String enum { draft; active; closed; };
```

## Template Entity

```cds
using { cuid, managed } from '@sap/cds/common';

namespace my.project;

entity SalesOrders : cuid, managed {
    orderNumber : String(20)   @mandatory;
    customer    : Association to BusinessPartners;
    orderDate   : Date;
    totalAmount : Amount;
    status      : Status default 'draft';
    items       : Composition of many SalesOrderItems on items.parent = $self;
}

entity SalesOrderItems : cuid, managed {
    parent      : Association to SalesOrders;
    product     : Association to Products;
    quantity    : Integer;
    unitPrice   : Amount;
    netAmount   : Amount;
}
```

## Sample Data (CSV)

Tạo file CSV trong `db/data/`:
- Đặt tên: `my.project-SalesOrders.csv` (namespace-EntityName)
- Cột header = tên field trong CDS
- Dùng UUID cho ID

```csv
ID,orderNumber,customer_ID,orderDate,totalAmount,status
a1b2c3d4-...,SO-001,cust-uuid-...,2026-01-15,1500.00,active
```

## Checklist trước khi hoàn tất

- [ ] Dùng `cuid` và `managed` aspects
- [ ] Naming đúng convention (PascalCase entity, camelCase field)
- [ ] Association/Composition đúng kiểu quan hệ
- [ ] Có field `status` với giá trị default
- [ ] Sample data CSV khớp entity
