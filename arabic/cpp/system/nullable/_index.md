---
title: "فئة System::Nullable"
linktitle: "قابل للفراغ"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Nullable. إعلان مسبق في C++."
type: docs
weight: 5200
url: /ar/cpp/system/nullable/
---
## Nullable class


إعلان مسبق.

```cpp
template<typename T>class Nullable
```


| معامل | الوصف |
| --- | --- |
| T | نوع القيمة الأساسي الذي يتم توسيعه بواسطة فئة [Nullable](./) |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [Equals](./equals/)(const T1\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي مساوية للقيمة التي يمثلها الكائن [Nullable](./) المحدد. |
| [get_HasValue](./get_hasvalue/)() const | يحدد ما إذا كان الكائن الحالي يمثل أي قيمة. |
| [get_Value](./get_value/)() const | يعيد نسخة من القيمة التي يمثلها الكائن الحالي. |
| [GetHashCode](./gethashcode/)() const | يعيد رمز تجزئة للكائن الحالي. |
| [GetValueOrDefault](./getvalueordefault/)(T) | يعيد القيمة التي يمثلها الكائن الحالي أو القيمة المحددة إذا كانت القيمة التي يمثلها الكائن الحالي فارغة. |
| [GetValueOrDefault](./getvalueordefault/)() |  |
| [IsNull](./isnull/)() const | يحدد ما إذا كان الكائن الحالي يمثل قيمة فارغة. |
| [Nullable](./nullable/)() | ينشئ مثيلًا يمثل قيمة فارغة. |
| [Nullable](./nullable/)(std::nullptr_t) | ينشئ مثيلًا يمثل null. |
| [Nullable](./nullable/)(const T1\&) | ينشئ مثيلًا من فئة [Nullable](./) يمثل القيمة المحددة محوّلة (إذا لزم الأمر) إلى قيمة النوع الأساسي T. |
| [Nullable](./nullable/)(const Nullable\<T1\>\&) | ينشئ مثيلًا يمثل قيمة يتم تمثيلها بواسطة الكائن [Nullable](./) المحدد. قد يمثل الكائن القابل للفراغ المحدد قيمة من نوع مختلف عن النوع الأساسي للمثيل المُنشأ، وفي هذه الحالة يتم تحويل القيمة الممثلة إلى قيمة من النوع T. |
| [NullableBoolHelper](./nullableboolhelper/)(const T1\&, const std::function\<bool()>\&, bool) const | دالة مساعدة للتحقق مما إذا كان هذا و **other** كلاهما غير فارغين واستدعاء دالة لامبدا إذا كان الأمر كذلك. تُستخدم في implementation.s. |
| [operator const T &](./operatorconstt&/)() const | يعيد إشارة ثابتة إلى القيمة التي يمثلها الكائن الحالي. |
| [operator!=](./operator!=/)(std::nullptr_t) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي غير فارغة. |
| [operator!=](./operator!=/)(const T1\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي غير مساوية للقيمة المحددة. |
| [operator!=](./operator!=/)(const Nullable\<T1\>\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي غير مساوية للقيمة التي يمثلها الكائن [Nullable](./) المحدد. |
| [operator&=](./operator&=/)(bool) | يطبق [operator&=()](./operator&=/) على القيمة التي يمثلها الكائن الحالي باستخدام القيمة المحددة كمعامل جانبي أيمن. |
| [operator+](./operator+/)(std::nullptr_t) const | يعيد مثيًرا مُنشأً افتراضيًا لفئة Nullable<T>. |
| [operator+](./operator+/)(const T1\&) const | يجمع القيم القابلة للـ null والقيم غير القابلة للـ null. |
| [operator+](./operator+/)(const Nullable\<T1\>\&) const | يجمع القيم القابلة للـ null. |
| [operator+=](./operator+=/)(std::nullptr_t) | يعيد ضبط الكائن الحالي بحيث يمثل قيمة null. |
| [operator+=](./operator+=/)(const T1\&) | يطبق [operator+=()](./operator+=/) على القيمة التي يمثلها الكائن الحالي باستخدام القيمة المحددة كمعامل على الجانب الأيمن. |
| [operator+=](./operator+=/)(const Nullable\<T1\>\&) | يطبق [operator+=()](./operator+=/) على القيمة التي يمثلها الكائن الحالي باستخدام القيمة التي يمثلها الكائن [Nullable](./) المحدد كمعامل على الجانب الأيمن. |
| [operator-](./operator-/)(T1) const | يطرح القيم القابلة للـ null والقيم الموجهة إلى null. |
| [operator-](./operator-/)(const T1\&) const | يطرح القيم القابلة للـ null والقيم غير القابلة للـ null. |
| [operator-](./operator-/)(const Nullable\<T1\>\&) const | يطرح القيم القابلة للـ null. |
| [operator-=](./operator-=/)(T1) | يعيد مثيًرا من فئة [Nullable](./) يمثل قيمة null. |
| [operator-=](./operator-=/)(const T1\&) | يطبق [operator-=()](./operator-=/) على القيمة التي يمثلها الكائن الحالي باستخدام القيمة المحددة كمعامل على الجانب الأيمن. |
| [operator-=](./operator-=/)(const Nullable\<T1\>\&) | يطبق [operator-=()](./operator-=/) على القيمة التي يمثلها الكائن الحالي باستخدام القيمة التي يمثلها الكائن [Nullable](./) المحدد كمعامل على الجانب الأيمن. |
| [operator<](./operator_/)(std::nullptr_t) const | دائمًا يعيد false. |
| [operator<](./operator_/)(const T1\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي أصغر من القيمة المحددة بتطبيق [operator<()](./operator_/) على هاتين القيمتين. |
| [operator<](./operator_/)(const Nullable\<T1\>\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي أصغر من القيمة التي يمثلها الكائن [Nullable](./) المحدد بتطبيق [operator<()](./operator_/) على هاتين القيمتين. |
| [operator<=](./operator_=/)(std::nullptr_t) const | دائمًا يعيد false. |
| [operator<=](./operator_=/)(const T1\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي أصغر أو مساوية للقيمة المحددة بتطبيق [operator<=()](./operator_=/) على هاتين القيمتين. |
| [operator<=](./operator_=/)(const Nullable\<T1\>\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي أصغر أو مساوية للقيمة التي يمثلها الكائن [Nullable](./) المحدد بتطبيق [operator<=()](./operator_=/) على هاتين القيمتين. |
| [operator=](./operator=/)(std::nullptr_t) | يعين قيمة null للكائن الحالي. |
| [operator=](./operator=/)(const T1\&) | يستبدل القيمة التي يمثلها الكائن حالياً بالقيمة المحددة. |
| [operator=](./operator=/)(const Nullable\<T1\>\&) | يستبدل القيمة التي يمثلها الكائن حالياً بالقيمة المحددة. |
| [operator==](./operator==/)(std::nullptr_t) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي هي null. |
| [operator==](./operator==/)(const T1\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي مساوية للقيمة المحددة. |
| [operator==](./operator==/)(const Nullable\<T1\>\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي مساوية للقيمة التي يمثلها الكائن [Nullable](./) المحدد. |
| [operator>](./operator_/)(std::nullptr_t) const | دائمًا يعيد false. |
| [operator>](./operator_/)(const T1\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي أكبر من القيمة المحددة بتطبيق [operator>()](./operator_/) على هاتين القيمتين. |
| [operator>](./operator_/)(const Nullable\<T1\>\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي أكبر من القيمة التي يمثلها الكائن [Nullable](./) المحدد بتطبيق [operator>()](./operator_/) على هاتين القيمتين. |
| [operator>=](./operator_=/)(std::nullptr_t) const | دائمًا يعيد false. |
| [operator>=](./operator_=/)(const T1\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي أكبر أو مساوية للقيمة التي يمثلها الكائن المحدد بتطبيق [operator>=()](./operator_=/) على هاتين القيمتين. |
| [operator>=](./operator_=/)(const Nullable\<T1\>\&) const | يحدد ما إذا كانت القيمة التي يمثلها الكائن الحالي أكبر أو مساوية للقيمة التي يمثلها الكائن [Nullable](./) المحدد بتطبيق [operator>=()](./operator_=/) على هاتين القيمتين. |
| [operator | =](./operator_=/)(bool) | يطبق [operator | =()](./operator_=/) إلى القيمة التي يمثلها الكائن الحالي باستخدام القيمة المحددة كمعامل على الجانب الأيمن. |
| [reset](./reset/)() | يضبط القيمة الممثلة حاليًا إلى null. |
| [set_Value](./set_value/)(const T\&) | يضبط قيمة جديدة للكائن القابل للـ null. |
| [ToString](./tostring/)() const | يحوّل القيمة التي يمثلها الكائن الحالي إلى سلسلة. |
## Typedefs

| تعريف نوع | الوصف |
| --- | --- |
| [ValueType](./valuetype/) | اسم مستعار لنوع القيمة التي يمثلها هذا الصنف. |
## ملاحظات


يمثل قيمة من النوع المحدد يمكن تعيينها إلى null. يجب تخصيص هذا النوع على المكدس وتمريره إلى الدوال بالقيمة أو بالمرجع. لا تستخدم أبداً فئة [System::SmartPtr](../smartptr/) لإدارة كائنات هذا النوع.

## انظر أيضًا

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
