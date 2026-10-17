# Data Model

## Objective
Document the analytical data model used by the Business Operation Dashboard.

## Modeling Approach
The warehouse is intended to follow dimensional modeling principles, separating measurable business events from descriptive dimensions.

## Main Fact Areas

### Sales Fact
Potential measures and attributes include:
- Sales quantity
- Sales amount
- Return quantity and amount
- Invoice date
- Product, customer, and company references
- Sales office and broker, where available

### Inventory Fact
Potential measures and attributes include:
- Inventory movement quantity
- Inventory valuation, where reliable
- Voucher date and type
- Warehouse and product references
- Voucher status

### Budget Fact
Potential measures and attributes include:
- Budget amount or quantity
- Budget period
- Company and product/category references
- Budget version or scenario, where available

## Shared Dimensions
- Date
- Company
- Product or material
- Customer
- Warehouse
- Currency
- Classification
- Other dimensions required by validated reporting needs

## Modeling Rules
- Define the grain of every fact table explicitly.
- Use stable keys for relationships.
- Avoid ambiguous relationship paths.
- Reuse conformed dimensions across fact tables where appropriate.
- Define how returns, missing values, and historical changes are handled.
- Validate cardinality and referential integrity.

## Status
This document describes the intended logical model. Final tables, columns, keys, and relationships must be confirmed against the implemented warehouse and available source data.
# مدل داده

## هدف
مستندسازی مدل تحلیلی داده مورد استفاده در داشبورد عملیات کسب‌وکار.

## رویکرد مدل‌سازی
هدف، استفاده از اصول مدل‌سازی ابعادی در انبار داده است؛ به‌گونه‌ای که رویدادهای قابل‌اندازه‌گیری کسب‌وکار از ابعاد توصیفی جدا شوند.

## حوزه‌های اصلی جداول واقعیت

### واقعیت فروش
شاخص‌ها و ویژگی‌های احتمالی:
- مقدار فروش
- مبلغ فروش
- مقدار و مبلغ برگشت از فروش
- تاریخ فاکتور
- ارجاع به محصول، مشتری و شرکت
- دفتر فروش و واسطه فروش، در صورت وجود داده

### واقعیت موجودی
شاخص‌ها و ویژگی‌های احتمالی:
- مقدار گردش موجودی
- ارزش‌گذاری موجودی، در صورت قابل‌اعتمادبودن داده‌ها
- تاریخ و نوع سند انبار
- ارجاع به انبار و محصول
- وضعیت سند

### واقعیت بودجه
شاخص‌ها و ویژگی‌های احتمالی:
- مبلغ یا مقدار بودجه
- دوره بودجه
- ارجاع به شرکت و محصول یا گروه محصول
- نسخه یا سناریوی بودجه، در صورت وجود

## ابعاد مشترک
- تاریخ
- شرکت
- محصول یا ماده
- مشتری
- انبار
- ارز
- طبقه‌بندی
- سایر ابعاد موردنیاز بر اساس نیازهای تأییدشده گزارش‌گیری

## قواعد مدل‌سازی
- سطح دانه‌بندی هر جدول واقعیت به‌صورت دقیق تعریف شود.
- برای روابط از کلیدهای پایدار استفاده شود.
- از ایجاد مسیرهای ارتباطی مبهم جلوگیری شود.
- در صورت مناسب‌بودن، ابعاد مشترک بین جداول واقعیت استفاده شوند.
- نحوه مدیریت برگشت‌ها، مقادیر نامشخص و تغییرات تاریخی مشخص شود.
- تعدادپذیری روابط و یکپارچگی ارجاعی اعتبارسنجی شوند.

## وضعیت
این مستند مدل منطقی موردنظر را توصیف می‌کند. جدول‌ها، ستون‌ها، کلیدها و روابط نهایی باید با انبار داده پیاده‌سازی‌شده و داده‌های موجود تطبیق داده شوند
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
.
