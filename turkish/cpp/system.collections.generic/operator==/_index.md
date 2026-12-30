---
title: "System::Collections::Generic::operator== yöntemi"
linktitle: "operator=="
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::operator== yöntemi. İki anahtar-değer çiftini ''equals'' (eşitlik) semantiğiyle karşılaştırır. Her iki anahtar ve değer için C++'ta tanımlı olan operator == ya da EqualsTo yöntemini kullanır."
type: docs
weight: 6100
url: /tr/cpp/system.collections.generic/operator==/
---
## System::Collections::Generic::operator== method


İki anahtar-değer çiftini 'equals' semantiğiyle karşılaştırır. Her iki anahtar ve değer için tanımlı olan operator == ya da EqualsTo yöntemini kullanır.

```cpp
template<typename TKey,typename TValue> bool System::Collections::Generic::operator==(const KeyValuePair<TKey, TValue> &left, const KeyValuePair<TKey, TValue> &right)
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

Anahtarlar ve değerler eşleşiyorsa doğru, aksi takdirde yanlış.

## Ayrıca Bakınız

* Class [KeyValuePair](../keyvaluepair/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
