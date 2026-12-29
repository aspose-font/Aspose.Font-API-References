---
title: "System::Buffers::MemoryHandle sınıfı"
linktitle: "MemoryHandle"
second_title: "Aspose.Font C++ için"
description: "System::Buffers::MemoryHandle sınıfı. C++'ta bir bellek bloğuna bir işaretçi temsil eder."
type: docs
weight: 500
url: /tr/cpp/system.buffers/memoryhandle/
---
## MemoryHandle class


Bellek bloğuna bir tutamağı temsil eder.

```cpp
class MemoryHandle : public System::IDisposable,
                     public System::Details::BoxableObjectBase
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [ASPOSECPP_VALUE_TYPE_IMPLEMENTS_INTERFACES](./asposecpp_value_type_implements_interfaces/)() |  |
| virtual [Dispose](./dispose/)() | Bellek işaretçisi tarafından tutulan kaynakları serbest bırakır. |
| [get_Pointer](./get_pointer/)() const | Bu işaretçiyle ilişkili ham bellek işaretçisini alır. |
| [MemoryHandle](./memoryhandle/)(void *) | Yeni bir [MemoryHandle](./) örneği başlatır. |
## Açıklamalar


Bu değer tipi ham bir bellek işaretçisini sarar ve kullanılabilir bir işaretçi soyutlaması sağlar. Buffer ile ilgili API'lerde bir bellek bölgesi sahipliğini temsil etmek için kullanılır. Gerçek bellek yönetimi (ayırma ve serbest bırakma) bu tip tarafından yapılmaz. Tüm nesneler C++'ta taşınamaz, bu yüzden sadece bellek bloğuna bir işaretçi tutar.
## Ayrıca Bakınız

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
