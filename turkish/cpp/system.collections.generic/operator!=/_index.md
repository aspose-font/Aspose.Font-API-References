---
title: "System::Collections::Generic::operator!= yöntemi"
linktitle: "operator!="
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::operator!= yöntemi. C++'ta ters ''equals'' semantiği kullanarak iki anahtar-değer çiftini karşılaştırır."
type: docs
weight: 5800
url: /tr/cpp/system.collections.generic/operator!=/
---
## System::Collections::Generic::operator!= method


İki anahtar-değer çiftini ters 'equals' semantiği kullanarak karşılaştırır.

```cpp
template<typename TKey,typename TValue> bool System::Collections::Generic::operator!=(const KeyValuePair<TKey, TValue> &left, const KeyValuePair<TKey, TValue> &right)
```


| Parametre | Açıklama |
| --- | --- |
| TKey | Anahtar türü. |
| TValue | Değer tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sol | const KeyValuePair\<TKey, TValue\>\& | LHS işlenen. |
| sağ | const KeyValuePair\<TKey, TValue\>\& | RHS işlenen. |

### ReturnValue

True ise hem anahtarlar hem de değerler eşleşmez, false aksi takdirde.

## Ayrıca Bakınız

* Class [KeyValuePair](../keyvaluepair/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
