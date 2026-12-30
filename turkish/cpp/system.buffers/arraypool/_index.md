---
title: "System::Buffers::ArrayPool sınıfı"
linktitle: "ArrayPool"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::ArrayPool sınıfı. C++'ta yönetilen dizi örneklerini (ArrayPtr<T>) yeniden kullanmak için iş parçacığı güvenli bir havuz sağlar."
type: docs
weight: 200
url: /tr/cpp/system.buffers/arraypool/
---
## ArrayPool class


Yönetilen dizi örneklerini ([ArrayPtr<T>](../../system/arrayptr/)) yeniden kullanmak için iş parçacığı güvenli bir havuz sağlar.

```cpp
template<typename T>class ArrayPool : public System::Object
```


| Parametre | Açıklama |
| --- | --- |
| T | Havuzlanan dizilerde tutulan öğelerin türü. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| explicit [ArrayPool](./arraypool/)(int32_t, int32_t) | Bir [ArrayPool](./) örneği oluşturur. |
| static [Create](./create/)(int32_t, int32_t) | Özel yapılandırma seçenekleriyle yeni bir havuz örneği oluşturur. |
| static [get_Shared](./get_shared/)() | İşlem genelindeki paylaşılan havuz örneğini alır. Örnek, ilk erişimde tembel bir şekilde oluşturulur ve varsayılan seçeneklerle yapılandırılır. |
| [Rent](./rent/)(int32_t) | En az **minimumLength** uzunluğunda bir tampon elde eder. |
| [Return](./return/)(const ArrayPtr\<T\>\&, bool) | Daha önce kiralanmış bir tamponu havuza geri döndürür. |

## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
