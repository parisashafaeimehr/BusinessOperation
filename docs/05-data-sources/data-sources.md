# Data Sources

## Objective
Maintain an inventory of source systems and document their role in the Business Operation Dashboard.

## Source Inventory

| Source | Description | Main Data Areas | Status |
|---|---|---|---|
| ARF ERP | ERP source for the ARF company | Sales and related operational data | To be validated |
| ARC ERP | ERP source for the ARC company | Sales and operational data | To be validated |
| Raysun ERP | ERP source for the Raysun company | Sales and operational data | To be validated |
| NSD Sources | Additional source databases | Inventory and other operational data | To be validated |
| Budget Data | Budget-related data source | Budget and performance comparison | To be validated |
| Reference Data | Supporting reference datasets | Dates, exchange rates, oil prices, classifications | To be validated |

## Data Source Documentation
For each source, document:
- System and database name
- Server or connection reference, stored securely where necessary
- Tables, views, and relevant fields
- Data owner and business contact
- Refresh frequency
- Extraction method
- Data quality issues
- Known limitations and dependencies

## Data Access and Security
- Credentials must not be stored in source control.
- Connection strings and sensitive infrastructure details must be managed securely.
- Access should follow the principle of least privilege.
- Source-system changes must be assessed for their impact on downstream data structures and reports.

## Validation
Source details and availability must be confirmed with the technical owner before being treated as production-ready documentation.
# منابع داده

## هدف
ایجاد فهرست منابع داده و مستندسازی نقش هر منبع در داشبورد عملیات کسب‌وکار.

## فهرست منابع

| منبع | توضیح | حوزه‌های اصلی داده | وضعیت |
|---|---|---|---|
| ERP شرکت ARF | سامانه ERP شرکت ARF | فروش و داده‌های عملیاتی مرتبط | نیازمند اعتبارسنجی |
| ERP شرکت ARC | سامانه ERP شرکت ARC | فروش و داده‌های عملیاتی | نیازمند اعتبارسنجی |
| ERP شرکت Raysun | سامانه ERP شرکت Raysun | فروش و داده‌های عملیاتی | نیازمند اعتبارسنجی |
| منابع NSD | پایگاه‌های داده تکمیلی | موجودی و سایر داده‌های عملیاتی | نیازمند اعتبارسنجی |
| داده‌های بودجه | منبع داده‌های بودجه‌ای | مقایسه بودجه و عملکرد | نیازمند اعتبارسنجی |
| داده‌های مرجع | مجموعه‌داده‌های پشتیبان | تاریخ، نرخ ارز، قیمت نفت و طبقه‌بندی‌ها | نیازمند اعتبارسنجی |

## مستندات هر منبع داده
برای هر منبع، موارد زیر مستند شوند:
- نام سامانه و پایگاه داده
- نام سرور یا مشخصات اتصال؛ با نگهداری امن اطلاعات حساس
- جدول‌ها، نماها و فیلدهای مرتبط
- مالک داده و رابط کسب‌وکار
- تناوب به‌روزرسانی
- روش استخراج داده
- مشکلات کیفیت داده
- محدودیت‌ها و وابستگی‌های شناخته‌شده

## دسترسی و امنیت داده
- اطلاعات احراز هویت نباید در مخزن کد ذخیره شوند.
- رشته‌های اتصال و اطلاعات حساس زیرساخت باید به‌صورت امن مدیریت شوند.
- دسترسی‌ها باید بر اساس اصل حداقل دسترسی اعطا شوند.
- تغییرات سامانه‌های مبدأ باید از نظر اثر بر ساختار داده‌ها و گزارش‌های پایین‌دستی بررسی شوند.

## اعتبارسنجی
جزئیات و دسترس‌پذیری هر منبع باید پیش از نهایی‌شدن مستندات عملیاتی، با مسئول فنی آن تأیید شود.
