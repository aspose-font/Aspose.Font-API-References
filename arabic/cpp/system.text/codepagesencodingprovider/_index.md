---
title: "فئة System::Text::CodePagesEncodingProvider"
linktitle: "CodePagesEncodingProvider"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Text::CodePagesEncodingProvider. تمثل مزود ترميزات يوفّر ترميزات لصفحات شيفرة محددة في C++."
type: docs
weight: 200
url: /ar/cpp/system.text/codepagesencodingprovider/
---
## CodePagesEncodingProvider class


يمثل موفر ترميزات يزوّد ترميزات لصفحات شيفرة محددة.

```cpp
class CodePagesEncodingProvider : public System::Text::EncodingProvider
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| static [get_Instance](./get_instance/)() | يحصل على النسخة المفردة من [CodePagesEncodingProvider](./). |
| [GetEncoding](./getencoding/)(const String\&) override | يحصل على الترميز المرتبط بالاسم المحدد. |
| [GetEncoding](./getencoding/)(int) override | يحصل على الترميز المرتبط بمعرف صفحة الشيفرة المحدد. |
## ملاحظات


عادةً ما تُستخدم هذه الفئة لتسجيل واسترجاع الترميزات لصفحات شيفرة [Windows](../../system.windows/) (مثل Windows-1252، ISO-8859-1) التي لا يدعمها بشكل افتراضي الفئة [Encoding](../encoding/) القياسية، وتتوفر فقط في إطار عمل .NET لسطح المكتب.
## انظر أيضًا

* Class [EncodingProvider](../encodingprovider/)
* Namespace [System::Text](../)
* Library [Aspose.Font for C++](../../)
