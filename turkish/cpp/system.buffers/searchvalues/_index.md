---
title: "System::Buffers::SearchValues sınıfı"
linktitle: "SearchValues"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::SearchValues sınıfı. Verimli arama için optimize edilmiş, değiştirilemez, yalnızca okunabilir bir değer kümesi sağlar. Değerler bir hash kümesinde depolanır, bu yüzden Contains() C++'ta ortalama O(1) bir arama gerçekleştirir."
type: docs
weight: 900
url: /tr/cpp/system.buffers/searchvalues/
---
## SearchValues class


Verimli arama için optimize edilmiş, değiştirilemez, yalnızca okunabilir bir değer kümesi sağlar. Değerler bir hash kümesinde depolanır, bu yüzden [Contains()](./contains/) ortalama O(1) bir arama gerçekleştirir.

```cpp
template<typename T>class SearchValues : public System::Object
```


| Parametre | Açıklama |
| --- | --- |
| T | Aranacak değerlerin türü. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [Contains](./contains/)(T) const | Belirtilen değerin küme içinde bulunup bulunmadığını belirler. |
| static [Create](./create/)(const ReadOnlySpan\<T\>\&) | Belirtilen değer kümesinden bir [SearchValues](./) örneği oluşturur. |
| [SearchValues](./searchvalues/)() | Boş bir [SearchValues](./) örneği oluşturur. |

## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
