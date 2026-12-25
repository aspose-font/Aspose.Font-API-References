---
title: "فئة Aspose::Font::MultiLanguageString"
linktitle: "MultiLanguageString"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::MultiLanguageString. تمثّل سلسلة متعددة اللغات في C++."
type: docs
weight: 2800
url: /ar/cpp/aspose.font/multilanguagestring/
---
## MultiLanguageString class


يمثل سلسلة متعددة اللغات.

```cpp
class MultiLanguageString : public System::Object
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [AddLanguageString](./addlanguagestring/)(const System::String\&, int32_t) | يضيف سلسلة بلغة محددة. |
| [ContainsString](./containsstring/)(const System::String\&) | يرجع true إذا كانت السلسلة موجودة داخل جميع سلاسل اللغات. |
| [Equals](./equals/)(System::SharedPtr\<System::Object\>) override | يرجع true إذا تم اعتبار الكائنات متساوية. |
| [get_IsEmpty](./get_isempty/)() | True، إذا لم يكن لدى [MultiLanguageString](./) سلاسل للغات. |
| [GetAllLanguageIds](./getalllanguageids/)() | يحصل على معرفات اللغات لجميع السلاسل أو مصفوفة فارغة إذا لم توجد سلاسل. |
| [GetAllStrings](./getallstrings/)() | يرجع جميع السلاسل لجميع اللغات. |
| [GetEnglishString](./getenglishstring/)() | يرجع السلسلة الإنجليزية إذا وجدت. وإلا يرجع أول سلسلة غير إنجليزية. |
| [GetHashCode](./gethashcode/)() const override | تنفيذ GetHashCode. |
| [GetStringForLanguageId](./getstringforlanguageid/)(int32_t) | يرجع السلسلة المتعلقة بمعرف اللغة الممرَّر، إذا وجدت. وإلا سلسلة فارغة. |
| [MultiLanguageString](./multilanguagestring/)() | ينشئ سلسلة متعددة اللغات فارغة. |
## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
