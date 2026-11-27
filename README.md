# مكتبة itertools للغة APL

كلمات عربية إضافية للغة APL (itertools).

## التثبيت

```
عمار مكتبة تحميل itertools
```

أو من داخل مشروعك:

```apl
استورد itertools
```

## الاستخدام

المكتبة مكتوبة بـ Python القياسي بس، مفيش أي حزمة خارجية.

## الكلمات اللي بتضيفها

| الكلمة | تقابل في Python | النوع |
|---|---|---|
| `تكرار_لا نهائي` | `itertools.cycle` | دالة |
| `كرر_لا نهائي` | `itertools.repeat` | دالة |
| `تجميع` | `itertools.chain` | دالة |
| `ضغط` | `itertools.compress` | دالة |
| `قطّع` | `itertools.islice` | دالة |
| `توافيق_مع_إرجاع` | `itertools.combinations_with_replacement` | دالة |
| `ناتج_ديكارتي` | `itertools.product` | دالة |
| `اجمع_مفتاح` | `itertools.groupby` | دالة |
| `تراكم` | `itertools.accumulate` | دالة |
| `زوجي` | `itertools.zip_longest` | دالة |
| `فلتر` | `filter` | دالة |
| `خريطة` | `map` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `itertools_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

PSF-2.0. المكتبة دي مكتوبة لـ APL، وAPL نفسها مبنية على Python ومرخّصة بنفس رخصة Python.
