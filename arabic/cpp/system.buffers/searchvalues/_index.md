---
title: "فئة System::Buffers::SearchValues"
linktitle: "SearchValues"
second_title: "Aspose.Font لـ C++"
description: "فئة System::Buffers::SearchValues. توفر مجموعة غير قابلة للتغيير، للقراءة فقط من القيم مُحسّنة للبحث الفعال. تُخزن القيم في مجموعة تجزئة، لذا فإن Contains() تُجري بحثًا متوسطًا O(1) في C++."
type: docs
weight: 900
url: /ar/cpp/system.buffers/searchvalues/
---
## SearchValues class


توفر مجموعة غير قابلة للتغيير، للقراءة فقط من القيم مُحسّنة للبحث الفعال. تُخزن القيم في مجموعة تجزئة، لذا فإن [Contains()](./contains/) تُجري بحثًا متوسطًا O(1).

```cpp
template<typename T>class SearchValues : public System::Object
```


| معامل | الوصف |
| --- | --- |
| T | نوع القيم المراد البحث عنها. |
## الطرق

| طريقة | الوصف |
| --- | --- |
| [Contains](./contains/)(T) const | يحدد ما إذا كانت القيمة المحددة موجودة في المجموعة. |
| static [Create](./create/)(const ReadOnlySpan\<T\>\&) | ينشئ مثيلًا من [SearchValues](./) من مجموعة القيم المحددة. |
| [SearchValues](./searchvalues/)() | يبني مثيلًا فارغًا من [SearchValues](./). |

## انظر أيضًا

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
