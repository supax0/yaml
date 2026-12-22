<div align="center">

<img src="https://raw.githubusercontent.com/sultan-language/sultanc-vscode/main/icons/sultanc-logo.svg" alt="SultanC" width="80">

# يامل

**قراءة ملفات الإعداد بصيغة YAML**

<img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">

**العربية** · [English](docs/en/README.md)

</div>

<div dir="rtl">

تحلل الحزمة ما تستعمله ملفات الإعداد من YAML 1.2 إلى وثيقة يبحث فيها بالمسار. وتركت عمدا الميزات التي تجعل YAML خطرة مع المدخلات غير الموثوقة.

## الميزات

- الخرائط والتسلسلات بالأسطر وفي السطر نفسه
- النص العادي والمقتبس والحرفي والمطوي
- قيم العدم والمنطق والأعداد الصحيحة والعائمة
- لكل خطأ نوعه ورقم سطره

## التثبيت

باستعمال [سوباكس](https://github.com/sultan-language/supax)، من دليل المشروع:

<div dir="ltr">

```sh
supax add yaml
```

</div>

## الوحدات

| الوحدة | الاسم الإنجليزي | المحتوى |
|---|---|---|
| `يامل.محلل` | `yaml.parser` | التحليل والقيم والبحث |

## ملاحظات

- تبلغ الحزمة عن المراسي والأسماء البديلة والوسوم والمفاتيح المركبة وتعدد الوثائق في ملف واحد بأنها غير مدعومة.
- تقرأ هذه الحزمة YAML ولا تكتبها.

## الترخيص

[MIT](LICENSE)

</div>
