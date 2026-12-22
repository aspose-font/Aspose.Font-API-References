---
title: "System::SequencePosition فئة"
linktitle: "SequencePosition"
second_title: "Aspose.Font لـ C++"
description: "System::SequencePosition class. يمثل موضع عنصر في تسلسل. يلف مرجعًا إلى كائن مقطع (عادةً ما يكون محتفظًا به بواسطة ReadOnlySequence) وإزاحة عددية داخل ذلك المقطع. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة System::SmartPtr لإدارة كائنات هذا النوع في C++."
type: docs
weight: 6300
url: /ar/cpp/system/sequenceposition/
---
## SequencePosition class


يمثل موضع عنصر في تسلسل. يلف مرجعًا إلى كائن مقطع (عادةً ما يكون محتفظًا به بواسطة ReadOnlySequence) وإزاحة عددية داخل ذلك المقطع. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](../smartptr/) لإدارة كائنات هذا النوع.

```cpp
class SequencePosition : public System::Details::BoxableObjectBase
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [Equals](./equals/)(const SequencePosition\&) const | يحدد ما إذا كان [SequencePosition](./) الحالي والموضع المحدد يمثلان نفس الموضع. |
| [GetHashCode](./gethashcode/)() const | يعيد رمز تجزئة للـ [SequencePosition](./) الحالي. |
| [GetInteger](./getinteger/)() const | يحصل على الإزاحة العددية التي تصاحب المقطع المشار إليه. |
| [GetObject](./getobject/)() const | يحصل على مرجع المقطع الذي يشير إليه هذا الموضع. |
| [SequencePosition](./sequenceposition/)() | ينشئ [SequencePosition](./) افتراضيًا لا يشير إلى أي مقطع. |
| explicit [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&) | ينشئ [SequencePosition](./) يحدد مرجع المقطع المحدد. |
| [SequencePosition](./sequenceposition/)(const SharedPtr\<Object\>\&, int32_t) | ينشئ [SequencePosition](./) يحدد مرجع المقطع المحدد وإزاحة عددية داخل ذلك المقطع. |
## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
