---
title: "System::Collections::Generic::operator== طريقة"
linktitle: "operator=="
second_title: "Aspose.Font لـ C++"
description: "System::Collections::Generic::operator== طريقة. يقارن زوجي مفتاح-قيمة باستخدام دلالات ''equals''. يستخدم المشغل == أو طريقة EqualsTo لكل من المفاتيح والقيم، أيهما معرف في C++."
type: docs
weight: 6100
url: /ar/cpp/system.collections.generic/operator==/
---
## System::Collections::Generic::operator== method


يقارن زوجي مفتاح-قيمة باستخدام دلالات 'equals'. يستخدم المشغل == أو طريقة EqualsTo لكل من المفاتيح والقيم، أيهما معرف.

```cpp
template<typename TKey,typename TValue> bool System::Collections::Generic::operator==(const KeyValuePair<TKey, TValue> &left, const KeyValuePair<TKey, TValue> &right)
```


| معامل | الوصف |
| --- | --- |
| TKey | نوع المفتاح. |
| TValue | نوع القيمة. |

| معامل | نوع | الوصف |
| --- | --- | --- |
| اليسار | const KeyValuePair\<TKey, TValue\>\& | المعامل LHS. |
| يمين | const KeyValuePair\<TKey, TValue\>\& | المعامل RHS. |

### ReturnValue

صحيح إذا تطابقت كلا المفتاحين والقيم، وإلا خاطئ.

## انظر أيضًا

* Class [KeyValuePair](../keyvaluepair/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
