Last updated: 2026-12-02

# مكتبة time للغة APL

كلمات عربية إضافية للغة APL (time).

## التثبيت

```
عمار مكتبة تحميل time
```

أو من داخل مشروعك:

```apl
استورد time
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `وقت` | `time.time` | دالة |
| `وقت_نص` | `time.ctime` | دالة |
| `وقت_عالمي` | `time.gmtime` | دالة |
| `وقت_محلي` | `time.localtime` | دالة |
| `مؤشر_أداء` | `time.perf_counter` | دالة |
| `تاريخ` | `datetime.date` | دالة |
| `مدة` | `datetime.timedelta` | دالة |
| `من_نص_وقت` | `datetime.datetime.strptime` | دالة |
| `لتنسيق_وقت` | `datetime.datetime.strftime` | دالة |
| `تنسيق_وقت` | `time.strftime` | دالة |
| `تحليل_وقت` | `time.strptime` | دالة |
| `سنة_الآن` | `datetime.datetime.now().year` | خاصية |
| `شهر_الآن` | `datetime.datetime.now().month` | خاصية |
| `يوم_الآن` | `datetime.datetime.now().day` | خاصية |
| `ساعة_الآن` | `datetime.datetime.now().hour` | خاصية |
| `دقيقة_الآن` | `datetime.datetime.now().minute` | خاصية |
| `ثانية_الآن` | `datetime.datetime.now().second` | خاصية |
| `يوم_أسبوع_الآن` | `datetime.datetime.now().weekday()` | خاصية |
| `الآن` | `datetime.datetime.now` | دالة |
| `اليوم` | `datetime.date.today` | دالة |
| `تاريخ_ووقت` | `datetime.datetime` | دالة |
| `وقت_رتيب` | `time.monotonic` | دالة |
| `وقت_عملية` | `time.process_time` | دالة |
| `وقت_فقط` | `datetime.time` | دالة |
| `وقت_نومي` | `time.sleep` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `time_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
