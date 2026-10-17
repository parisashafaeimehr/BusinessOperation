<div dir="rtl" align="right">

# ۲. منابع داده

**سرور:** `192.168.20.83` · **دیتابیس:** `DW_Staging` · **احراز هویت:** Windows Authentication

| شی | نوع | استفاده | یادداشت |
|---|---|---|---|
| `vwSalesInvoice` | View | فاکتور فروش و برگشتی | برگشتی با `InvoiceType = returninvoice` |
| `vwReturnSalesInvoice` | View | — | **در مدل استفاده نمی‌شود** |
| `vwInventoryDetail` | View | گردش و موجودی انبار | `QuantityKGunit` علامت‌دار |
| `vwCustomer` | View | مشتریان | |
| `vwProduct` | View | محصولات و نوع تامین | `ProcurementType` |
| `vwBudget` | View | بودجه فروش/تامین/تولید | `BudgetTitle` |
| `vwIntegratedMaterialClassification` (+ARF/RAY) | View | طبقه‌بندی کالا | ماهیت، گروه کالایی |
| `DimDate` | Table | تقویم شمسی | |
| `DimDollarRate` | Table | نرخ روزانه دلار | `ClosePrice` |
| `OilPrice` | Table | قیمت بورسی مواد اولیه | تاریخ شمسی (رشته) |
| `CustomerMap`، `BrokerMap`، `MaterialMapRahNsd`، `PartUnitRaysunNSD` | Table | نگاشت بین سیستم‌ها | |

## نکات فنی
- ستون‌های متنی دو collation دارند (`Persian_100_CI_AI` و `SQL_Latin1_General_CP1_CI_AS`). در SQL هنگام ترکیب باید `COLLATE DATABASE_DEFAULT` استفاده شود.
- کلیدهای جدول‌های Map از نوع `float` هستند؛ بهتر است `bigint` شوند.
- `sysdiagrams` نادیده گرفته شود.

</div>
