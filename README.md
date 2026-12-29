Last updated: 2026-12-02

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
| `عد_لا_نهائي` | `itertools.count` | دالة |
| `تكرار_لا_نهائي` | `itertools.cycle` | دالة |
| `كرر_لا_نهائي` | `itertools.repeat` | دالة |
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
| `تباديل_مع_إرجاع` | `itertools.product` | دالة |
| `تجميع_من_قوائم` | `itertools.chain.from_iterable` | دالة |
| `سلسلة` | `itertools.chain` | دالة |
| `فلترة_خاطئة` | `itertools.filterfalse` | دالة |

## الملفات

- `apl-library.json` — إعدادات المكتبة اللي مدير الحزم بيقراها.
- `itertools_funcs.py` — كود المكتبة.
- `LICENSE` — رخصة PSF-2.0 زي APL وبايثون.

## الرخصة

كود الربط والكلمات العربية هنا ملك APL ومترخّص PSF-2.0، زي APL وبايثون.

المكتبة بتستدعي وحدات من مكتبة Python القياسية، والحقوق هناك لمؤسسة Python وبرخصة PSF.
