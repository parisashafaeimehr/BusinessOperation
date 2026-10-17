<div dir="rtl" align="right">

# ۳. مدل داده

> ✱ ارتباطات زیر را در **Model View** کنترل و اصلاح کنید.

```mermaid
erDiagram
  DimDate ||--o{ vwSalesInvoice : "InvoiceDate"
  DimDate ||--o{ vwInventoryDetail : "InventoryVoucherDate"
  DimDate ||--o{ vwBudget : "Date"
  DimDate ||--o{ OilPrice : "Date"
  vwCustomer ||--o{ vwSalesInvoice : "UniqueCustomerID"
  vwProduct ||--o{ vwSalesInvoice : "ProductID"
  vwProduct ||--o{ vwInventoryDetail : "UniquePartID"
  vwIntegratedMaterialClassification ||--o{ vwSalesInvoice : "UniquePartID"
```

## ستون‌های سفارشی (Power Query) که در SQL وجود ندارند
| جدول | ستون | منطق |
|---|---|---|
| vwSalesInvoice | `QuantityTonnage` | اگر `ProductCode = 1023411` و سال شمسی ۱۴۰۱ یا ۱۴۰۲ → `Quantity`، در غیر این صورت `QuantityKGunit` |
| vwSalesInvoice / vwInventoryDetail / vwBudget | `DimDollarRate.ClosePrice` | نرخ دلار در تاریخ سند |
| vwSalesInvoice / vwInventoryDetail | `PriceDollar` | (تعریف را تکمیل کنید) |
| vwInventoryDetail | `InventoryVoucherTypeCategory`، `OperationCategory`، `InventoryFlowCategory`، `PartCategory` | نگاشت نوع سند (جدول نگاشت را مستند کنید) |
| vwSalesInvoice | `UniqueCustomerID`، `DimDate.Shamsi Year` | |

## جدول‌های پارامتر (Field Parameters)
`SalesParameter`، `SupplyParameter`، `ProductionParameter`، `BudgetParameter`، `ReturnParameter`، `INVParameter`، `CulParameter` و Calculation Group «تحلیل زمانی».

</div>
