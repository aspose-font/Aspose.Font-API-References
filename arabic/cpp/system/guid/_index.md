---
title: "System::Guid class"
linktitle: "Guid"
second_title: "Aspose.Font لـ C++"
description: "System::Guid class. تمثل معرفًا فريدًا عالميًا. يجب إنشاء هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة System::SmartPtr لإدارة كائنات هذا النوع في C++."
type: docs
weight: 3200
url: /ar/cpp/system/guid/
---
## Guid class


تمثل معرفًا فريدًا عالميًا. يجب إنشاء هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](../smartptr/) لإدارة كائنات هذا النوع.

```cpp
class Guid
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [CompareTo](./compareto/)(const Guid\&) const | ينفّذ مقارنة حسابية بين GUIDs التي تمثلها الكائنات الحالية والمحددة. |
| [Equals](./equals/)(const Guid\&) const | يحدد ما إذا كانت GUIDs التي تمثلها الكائنات الحالية والمحددة متساوية. |
| [GetHashCode](./gethashcode/)() const | يعيد رمز تجزئة للكائن الحالي. |
| [Guid](./guid/)() | ينشئ كائنًا يمثل GUID مكوّن من جميع الأصفار. |
| [Guid](./guid/)(const ArrayPtr\<uint8_t\>\&) | ينشئ كائنًا يمثل GUID محدد كمصفوفة من قيم عددية صحيحة غير موقعة 8-بت. |
| [Guid](./guid/)(const System::Details::ArrayView\<uint8_t\>\&) | ينشئ كائنًا يمثل GUID محدد كعرض لمصفوفة من قيم عددية صحيحة غير موقعة 8-بت. |
| [Guid](./guid/)(const String\&) | ينشئ كائنًا يمثل GUID محدد كسلسلة نصية. |
| [Guid](./guid/)(int32_t, int16_t, int16_t, const ArrayPtr\<uint8_t\>\&) | ينشئ نسخة من الفئة [Guid](./) من المكوّنات المحددة للـ GUID. |
| [Guid](./guid/)(int32_t, int16_t, int16_t, const System::Details::ArrayView\<uint8_t\>\&) | ينشئ نسخة من الفئة [Guid](./) من المكوّنات المحددة للـ GUID. |
| [Guid](./guid/)(int32_t, int16_t, int16_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t) | ينشئ نسخة من الفئة [Guid](./) من القيم الصحيحة غير الموقعة والبايتات المحددة. |
| [Guid](./guid/)(uint32_t, uint16_t, uint16_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t, uint8_t) | ينشئ نسخة من الفئة [Guid](./) من القيم الصحيحة غير الموقعة والبايتات المحددة. |
| [Guid](./guid/)(const Guid\&) | ينشئ كائنًا يمثل نفس GUID كما في الكائن المحدد. |
| static [NewGuid](./newguid/)() | ينشئ GUID جديدًا ويعيد كائن [Guid](./) يمثلّه. |
| [operator!=](./operator!=/)(const Guid\&) const | يحدد ما إذا كانت GUIDs الممثلة بواسطة الكائن الحالي والكائن المحدد غير متساوية. |
| [operator=](./operator=/)(const Guid\&) | يعين للكائن الحالي قيمة GUID الممثلة بواسطة كائن [Guid](./) المحدد. |
| [operator==](./operator==/)(const Guid\&) const | يحدد ما إذا كانت GUIDs التي تمثلها الكائنات الحالية والمحددة متساوية. |
| static [Parse](./parse/)(const String\&) | يحوّل تمثيل السلسلة المحدد لـ GUID إلى كائن [Guid](./) مكافئ. |
| [ToByteArray](./tobytearray/)() const | يحوّل GUID الممثل بواسطة الكائن الحالي إلى مصفوفة من البايتات. |
| [ToString](./tostring/)() const | يحوّل GUID الممثل بواسطة الكائن الحالي إلى تمثيله كسلسلة. |
| [ToString](./tostring/)(const String\&) const | يحوّل GUID الممثل بواسطة الكائن الحالي إلى تمثيله كسلسلة باستخدام تنسيق السلسلة المحدد. |
| [ToString](./tostring/)(const String\&, const SharedPtr\<Globalization::CultureInfo\>\&) const | يحوّل GUID الممثل بواسطة الكائن الحالي إلى تمثيله كسلسلة باستخدام تنسيق السلسلة المحدد والثقافة. |
| static [TryParse](./tryparse/)(const String\&, Guid\&) | يحاول تحويل السلسلة المحددة إلى كائن [Guid](./). |
| [~Guid](./~guid/)() | المدمر. |
## الحقول

| حقل | الوصف |
| --- | --- |
| static [Empty](./empty/) | يمثل GUID له قيمة 0. |
## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
