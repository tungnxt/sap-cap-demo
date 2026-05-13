# Skill: CDS Annotation cho Fiori Elements

> Sử dụng skill này khi thêm annotation CDS để render Fiori Elements UI (List Report, Object Page).

---

## File Convention

- Annotation tách riêng file: `srv/annotations/<entity-name>.cds`
- Hoặc gộp chung: `app/<fiori-app>/annotations.cds`
- Không viết annotation trong `db/schema.cds` (tách biệt data model và UI)

## Annotation cơ bản — List Report

```cds
using SalesService as service from '../../srv/sales-service';

// === Header Info ===
annotate service.SalesOrders with @(
    UI: {
        // --- Tiêu đề entity ---
        HeaderInfo: {
            TypeName      : 'Sales Order',
            TypeNamePlural: 'Sales Orders',
            Title         : { Value: orderNumber },
            Description   : { Value: customer.name }
        },

        // --- Cột hiển thị trong List Report ---
        LineItem: [
            { Value: orderNumber,  Label: 'Order No.' },
            { Value: customer.name, Label: 'Customer' },
            { Value: orderDate,    Label: 'Order Date' },
            { Value: totalAmount,  Label: 'Total',
              Criticality: criticality },
            { Value: status,       Label: 'Status',
              Criticality: statusCriticality }
        ],

        // --- Filter bar ---
        SelectionFields: [
            orderNumber,
            customer_ID,
            orderDate,
            status
        ]
    }
);
```

## Annotation — Object Page (Detail)

```cds
annotate service.SalesOrders with @(
    UI: {
        // --- Header facets ---
        HeaderFacets: [
            { $Type: 'UI.ReferenceFacet', Target: '@UI.FieldGroup#General' }
        ],

        // --- Field groups ---
        FieldGroup #General: {
            Data: [
                { Value: orderNumber, Label: 'Order Number' },
                { Value: orderDate,   Label: 'Order Date' },
                { Value: status,      Label: 'Status' },
                { Value: totalAmount, Label: 'Total Amount' }
            ]
        },

        FieldGroup #Customer: {
            Data: [
                { Value: customer.name,    Label: 'Customer Name' },
                { Value: customer.email,   Label: 'Email' },
                { Value: customer.phone,   Label: 'Phone' }
            ]
        },

        // --- Tabs / Sections ---
        Facets: [
            {
                $Type : 'UI.ReferenceFacet',
                Label : 'General Information',
                Target: '@UI.FieldGroup#General'
            },
            {
                $Type : 'UI.ReferenceFacet',
                Label : 'Customer Details',
                Target: '@UI.FieldGroup#Customer'
            },
            {
                $Type : 'UI.ReferenceFacet',
                Label : 'Line Items',
                Target: 'items/@UI.LineItem'
            }
        ]
    }
);
```

## Annotation — Line Items (Sub-table trong Object Page)

```cds
annotate service.SalesOrderItems with @(
    UI: {
        LineItem: [
            { Value: product.name, Label: 'Product' },
            { Value: quantity,     Label: 'Qty' },
            { Value: unitPrice,    Label: 'Unit Price' },
            { Value: netAmount,    Label: 'Net Amount' }
        ]
    }
);
```

## Value Help (Dropdown / Search Help)

```cds
annotate service.SalesOrders with {
    customer @(
        Common: {
            Text           : customer.name,
            TextArrangement: #TextFirst,
            ValueList      : {
                Label         : 'Customers',
                CollectionPath: 'BusinessPartners',
                Parameters    : [
                    { $Type: 'Common.ValueListParameterInOut',
                      LocalDataProperty: customer_ID,
                      ValueListProperty: 'ID' },
                    { $Type: 'Common.ValueListParameterDisplayOnly',
                      ValueListProperty: 'name' },
                    { $Type: 'Common.ValueListParameterDisplayOnly',
                      ValueListProperty: 'email' }
                ]
            }
        }
    );

    status @(
        Common: {
            ValueListWithFixedValues: true,
            ValueList: {
                CollectionPath: 'StatusValues',
                Parameters    : [
                    { $Type: 'Common.ValueListParameterInOut',
                      LocalDataProperty: status,
                      ValueListProperty: 'code' }
                ]
            }
        }
    );
};
```

## Criticality (Màu sắc trạng thái)

Thêm computed field `criticality` trong handler hoặc CDS:

| Giá trị | Màu | Dùng cho |
|---------|-----|----------|
| 0 | Neutral (grey) | Draft, Unknown |
| 1 | Negative (red) | Error, Rejected |
| 2 | Critical (orange) | Warning, Pending |
| 3 | Positive (green) | Success, Approved |

```javascript
// Trong handler (after READ)
if (order.status === 'active') order.statusCriticality = 3;
if (order.status === 'draft')  order.statusCriticality = 0;
if (order.status === 'closed') order.statusCriticality = 1;
```

## Checklist trước khi hoàn tất

- [ ] Annotation tách riêng file, không gộp vào schema.cds
- [ ] HeaderInfo có Title + Description
- [ ] LineItem có đủ cột chính
- [ ] SelectionFields có các filter thường dùng
- [ ] Value Help cho Association fields
- [ ] Criticality mapping cho status fields
- [ ] Object Page có Facets chia section rõ ràng
