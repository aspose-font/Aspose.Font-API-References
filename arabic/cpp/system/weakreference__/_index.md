---
title: "System::WeakReference<> فئة"
linktitle: "WeakReference<>"
second_title: "Aspose.Font لـ C++"
description: "System::WeakReference<> فئة. تمثل مرجعًا ضعيفًا، والذي يشير إلى كائن مع السماح بحذف ذلك الكائن في C++."
type: docs
weight: 8700
url: /ar/cpp/system/weakreference__/
---
## WeakReference<> class


يمثل مرجعًا ضعيفًا، يشير إلى كائن مع السماح بحذف ذلك الكائن.

```cpp
class WeakReference<> : public System::WeakReference<System::Object>
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_IsAlive](./get_isalive/)() const | يحصل على إشارة ما إذا كان الكائن المشار إليه بواسطة كائن [WeakReference](../weakreference/) الحالي قد تم حذفه. |
| [get_Target](./get_target/)() const | يحصل على الكائن (الهدف) المشار إليه بواسطة كائن [WeakReference](../weakreference/) الحالي. |
| [set_Target](./set_target/)(const SmartPtr\<Object\>\&) | يضبط الكائن (الهدف) المشار إليه بواسطة كائن [WeakReference](../weakreference/) الحالي. |
| [WeakReference](./weakreference/)() | المنشئ الافتراضي. |
| [WeakReference](./weakreference/)(std::nullptr_t) | منشئ من nullptr. |
| [WeakReference](./weakreference/)(const SmartPtr\<Object\>\&) | ينشئ مثيلًا جديدًا من فئة [WeakReference](../weakreference/)، يشير إلى الكائن المحدد. |
| [WeakReference](./weakreference/)(const SmartPtr\<Object\>\&, bool) | ينشئ مثيلًا جديدًا من فئة [WeakReference](../weakreference/)، يشير إلى الكائن المحدد. |
## انظر أيضًا

* Class [WeakReference](../weakreference/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
