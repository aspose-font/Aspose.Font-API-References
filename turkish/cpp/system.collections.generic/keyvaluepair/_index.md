---
title: "System::Collections::Generic::KeyValuePair class"
linktitle: "KeyValuePair"
second_title: "Aspose.Font C++ için"
description: "System::Collections::Generic::KeyValuePair class. Anahtar ve değer çifti. Bu tip yığına (stack) tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. C++'ta bu tipteki nesneleri yönetmek için System::SmartPtr sınıfını asla kullanmayın."
type: docs
weight: 3300
url: /tr/cpp/system.collections.generic/keyvaluepair/
---
## KeyValuePair class


Anahtar ve değer çifti. Bu tip yığına (stack) tahsis edilmeli ve fonksiyonlara değer olarak ya da referansla geçirilmelidir. Bu tipteki nesneleri yönetmek için [System::SmartPtr](../../system/smartptr/) sınıfını asla kullanmayın.

```cpp
template<typename TKey,typename TValue>class KeyValuePair
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_Key](./get_key/)() const | Anahtarı alır. |
| [get_Value](./get_value/)() const | Değeri alır. |
| [GetHashCode](./gethashcode/)() const | Anahtar-değer çiftinin karma değerini, anahtarın ve değerin karmalarını XORlayarak hesaplar. |
| [IsNull](./isnull/)() const | Her zaman yanlış döndürür. |
| [KeyValuePair](./keyvaluepair/)() | Boş anahtar-değer çifti başlatıcı. |
| [KeyValuePair](./keyvaluepair/)(const TKey\&, const TValue\&) | Yapıcı. |
| [KeyValuePair](./keyvaluepair/)(const std::pair\<OtherK, OtherV\>\&) | Tür dönüştürme yapıcı. |
| [operator<](./operator_/)(const KeyValuePair\&) const | [IComparer<KeyValuePair<TKey, TValue>>](../icomparer/) 'den türetilen sınıflar için yama, hiçbir şeyi karşılaştırmaz. |
| [ToString](./tostring/)() const | Anahtar-değer çiftini dizeye dönüştürür. |

## Ayrıca Bakınız

* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
