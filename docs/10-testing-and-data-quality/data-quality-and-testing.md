# Data Quality and Testing

## Objective
Define the checks required to assess data reliability and report correctness.

## Data Quality Checks
- Required fields are populated where applicable.
- Primary and business keys meet expected uniqueness rules.
- Date and numeric fields use valid data types and formats.
- Duplicate records are identified and handled according to documented rules.
- Relationships between facts and dimensions are valid.
- Source-to-staging and staging-to-warehouse record counts are reconciled.
- Currency and unit conversions are validated.
- Missing or unexpected values are investigated.

## Business Validation
- Sales totals are compared with approved source-system figures.
- Returns are checked to ensure they reduce net sales correctly.
- Inventory balances are reconciled with agreed inventory logic.
- Budget and actual values are compared at matching periods and organizational levels.
- Filters and time comparisons are tested.
- Company-level access restrictions are verified where implemented.

## Performance Testing
- Measure report load times.
- Review slow queries and model relationships.
- Test refresh duration and failure handling.
- Check performance with realistic data volumes.

## Issue Management
Each identified issue should record:
- Issue description
- Affected source, table, measure, or report
- Business impact
- Priority
- Assigned owner
- Resolution and validation status

## Acceptance Criteria
A report is ready for release when its key calculations are validated, critical data-quality issues are resolved or formally accepted, access controls are tested, and known limitations are documented.
# کیفیت داده و آزمون

## هدف
تعریف بررسی‌های موردنیاز برای ارزیابی قابلیت اعتماد داده‌ها و صحت گزارش‌ها.

## بررسی‌های کیفیت داده
- فیلدهای ضروری، در موارد لازم، دارای مقدار باشند.
- کلیدهای اصلی و کسب‌وکار قواعد یکتایی مورد انتظار را رعایت کنند.
- فیلدهای تاریخ و عددی از نوع داده و قالب معتبر استفاده کنند.
- رکوردهای تکراری شناسایی و طبق قواعد مستند مدیریت شوند.
- روابط بین جداول واقعیت و ابعاد معتبر باشند.
- تعداد رکوردها بین مبدأ و Staging و نیز بین Staging و انبار داده تطبیق داده شود.
- تبدیل ارز و واحدها اعتبارسنجی شوند.
- مقادیر ناموجود یا غیرمنتظره بررسی شوند.

## اعتبارسنجی کسب‌وکار
- مجموع فروش با اعداد تأییدشده سامانه مبدأ مقایسه شود.
- بررسی شود که برگشت از فروش به‌درستی فروش خالص را کاهش می‌دهد.
- مانده موجودی با منطق توافق‌شده محاسبه موجودی تطبیق داده شود.
- بودجه و عملکرد واقعی در دوره‌ها و سطوح سازمانی یکسان مقایسه شوند.
- فیلترها و مقایسه‌های زمانی آزمایش شوند.
- در صورت پیاده‌سازی، محدودیت دسترسی بر اساس شرکت بررسی شود.

## آزمون عملکرد
- زمان بارگذاری گزارش‌ها اندازه‌گیری شود.
- پرس‌وجوهای کند و روابط مدل بررسی شوند.
- مدت به‌روزرسانی و مدیریت خطا آزمایش شوند.
- عملکرد سیستم با حجم داده واقع‌بینانه بررسی شود.

## مدیریت مسائل
برای هر مسئله شناسایی‌شده باید موارد زیر ثبت شوند:
- شرح مسئله
- منبع، جدول، شاخص یا گزارش تحت تأثیر
- اثر بر کسب‌وکار
- اولویت
- مسئول پیگیری
- وضعیت رفع و اعتبارسنجی

## معیارهای پذیرش
گزارش زمانی آماده انتشار است که محاسبات کلیدی آن اعتبارسنجی شده باشند، مسائل بحرانی کیفیت داده رفع یا رسماً پذیرفته شده باشند، کنترل‌های دسترسی آزمایش شده باشند و محدودیت‌های شناخته‌شده مستند شده باشند.
