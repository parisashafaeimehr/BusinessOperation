# Business Rules and KPIs

## Objective
Centralize the business definitions and KPI calculation rules used in management reporting.

## Sales Rules
- Sales invoices and sales returns must be identified using validated source-system document types.
- Returns must reduce net sales quantities and amounts.
- Sales measures must use a consistent definition across reports.
- Currency conversion must use an approved exchange-rate source and documented date-selection logic.
- Quantity conversions must follow validated product-specific unit rules.

## Inventory Rules
- Inventory balances must be calculated using an agreed opening balance and movement logic.
- Receipts and issues must be classified consistently.
- Voucher status and document type must be considered when determining valid movements.
- Warehouse and product classifications must be validated before inventory categories are reported.

## Budget Rules
- Actual and budget measures must use compatible periods, units, and organizational levels.
- Budget variance must have a clearly defined sign convention.
- Missing budget values must not be silently treated as zero unless explicitly approved.

## KPI Catalogue

| KPI | Definition | Notes |
|---|---|---|
| Gross Sales | Sales before deducting returns, according to the approved rule | Confirm treatment of discounts and taxes |
| Net Sales | Sales less returns | Define amount and quantity separately |
| Sales Growth | Change in sales compared with the selected comparison period | Specify comparison logic |
| Budget Achievement | Actual divided by budget | Handle zero or missing budgets |
| Budget Variance | Actual minus budget | Use consistent units |
| Inventory Quantity | Valid inventory balance or movement quantity, as specified | Distinguish balance from movement |
| Customer Contribution | Customer sales divided by total sales | Define applicable filters |
| Customer RFM/RFMQ Score | Customer score calculated from approved behavioral metrics | Requires validated inputs and scoring rules |

## KPI Governance
Every KPI must have:
- Business definition
- Calculation formula
- Unit and format
- Data source
- Filter behavior
- Owner or approver
- Validation method

Changes to KPI definitions must be documented and communicated to report stakeholders.
# قواعد کسب‌وکار و شاخص‌های کلیدی عملکرد

## هدف
متمرکزکردن تعاریف کسب‌وکار و قواعد محاسبه شاخص‌هایی که در گزارش‌های مدیریتی استفاده می‌شوند.

## قواعد فروش
- فاکتورهای فروش و برگشت از فروش باید بر اساس انواع اسناد تأییدشده در سامانه مبدأ شناسایی شوند.
- برگشت از فروش باید مقدار و مبلغ خالص فروش را کاهش دهد.
- شاخص‌های فروش باید در تمام گزارش‌ها تعریف یکسانی داشته باشند.
- تبدیل ارز باید بر اساس منبع نرخ ارز تأییدشده و منطق مستند انتخاب تاریخ انجام شود.
- تبدیل واحد مقدار باید از قواعد معتبر و اختصاصی محصولات پیروی کند.

## قواعد موجودی
- مانده موجودی باید بر اساس موجودی اول دوره و منطق گردش تأییدشده محاسبه شود.
- رسیدها و حواله‌ها باید به‌صورت یکسان طبقه‌بندی شوند.
- هنگام تعیین گردش‌های معتبر، وضعیت و نوع سند باید در نظر گرفته شوند.
- پیش از گزارش موجودی به تفکیک گروه‌ها، طبقه‌بندی انبار و محصول باید اعتبارسنجی شود.

## قواعد بودجه
- شاخص‌های واقعی و بودجه باید از دوره، واحد و سطح سازمانی سازگار استفاده کنند.
- جهت مثبت یا منفی انحراف بودجه باید به‌روشنی تعریف شود.
- مقادیر بودجه ناموجود نباید بدون تأیید صریح، به‌صورت خودکار صفر در نظر گرفته شوند.

## فهرست شاخص‌های کلیدی

| شاخص | تعریف | ملاحظات |
|---|---|---|
| فروش ناخالص | فروش قبل از کسر برگشت‌ها، طبق قاعده تأییدشده | نحوه برخورد با تخفیف و مالیات مشخص شود |
| فروش خالص | فروش منهای برگشت از فروش | مبلغ و مقدار جداگانه تعریف شوند |
| رشد فروش | تغییر فروش نسبت به دوره مقایسه انتخاب‌شده | منطق مقایسه مشخص شود |
| تحقق بودجه | عملکرد واقعی تقسیم بر بودجه | بودجه صفر یا ناموجود مدیریت شود |
| انحراف بودجه | عملکرد واقعی منهای بودجه | واحدها یکسان باشند |
| مقدار موجودی | مانده معتبر یا مقدار گردش، مطابق تعریف شاخص | مانده از گردش تفکیک شود |
| سهم مشتری | فروش مشتری تقسیم بر کل فروش | فیلترهای محاسبه مشخص شوند |
| امتیاز RFM/RFMQ مشتری | امتیاز مشتری بر اساس معیارهای رفتاری تأییدشده | به ورودی‌ها و قواعد امتیازدهی معتبر نیاز دارد |

## راهبری شاخص‌ها
برای هر شاخص باید موارد زیر مشخص شوند:
- تعریف کسب‌وکار
- فرمول محاسبه
- واحد و قالب نمایش
- منبع داده
- رفتار فیلترها
- مالک یا تأییدکننده
- روش اعتبارسنجی

هرگونه تغییر در تعریف شاخص‌ها باید مستند و به ذی‌نفعان گزارش‌ها اطلاع داده شود
<div dir="rtl" align="right">

# ۷. قواعد کسب‌وکار

| قاعده | تعریف |
|---|---|
| فروش خالص | فقط `Invoice` منهای `returninvoice`؛ انواع دیگر فاکتور حساب نمی‌شوند |
| ارز | فاکتور با `CurrencyTitle = دلار` ← `ItemPrice × DimDollarRate.ClosePrice` |
| واحد مبلغ | ریال ÷ ۱۰¹⁰ = میلیارد تومان |
| تناژ فروش | `QuantityTonnage ÷ 1000`. **استثنا:** `ProductCode = 1023411` در سال‌های ۱۴۰۱ و ۱۴۰۲ از `Quantity` گرفته می‌شود، در غیر این صورت `QuantityKGunit` |
| قیمت میانگین | (مبلغ ریالی خالص ÷ کیلوگرم خالص) ÷ ۱۰ = تومان/کیلو |
| علامت انبار | ورود مثبت، خروج منفی؛ مصرف منفی است |
| موجودی | جمع تمام سندهای یک سال مالی شامل «ابتدای دوره»؛ تجمعی هر سال از صفر شروع می‌شود |
| گروه‌های کالای انبار | مواد اولیه: «روغن - مواد اولیه»، «روغن پایه - مواد اولیه» · نیمه ساخته · محصول: «محصولات»، «روغن - محصولات»، «روغن پایه - محصولات» |
| تامین | `InventoryVoucherType` ∈ {خرید داخلی، خرید خارجی} |
| تولید رسمی | «دریافت از تولید» + انبار «انبار محصول» + `ProcurementType = تولیدی` |
| مصرف | `InventoryVoucherTypeTotal = مصرف` |
| وضعیت مشتری | ≤۳۰ روز فعال · ≤۶۰ هشدار · ≤۹۰ در خطر · بیشتر غیرفعال |
| کیفیت برگشتی | ≤۲٪ A · ≤۵٪ B · ≤۱۰٪ C · بیشتر D |
| توازن زنجیره | min(تامین÷تولید، تولید÷فروش، ۱) |

</div>
.
