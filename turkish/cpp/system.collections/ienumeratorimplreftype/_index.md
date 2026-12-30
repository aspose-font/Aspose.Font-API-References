---
title: "System::Collections::IEnumeratorImplRefType sınıfı"
linktitle: "IEnumeratorImplRefType"
second_title: "Aspose.Font C++ için"
description: "System::Collections::IEnumeratorImplRefType sınıfı. Generic olmayan IEnumerator uygulamasını generic Iterator IEnumeratorImplRefType üzerine oluşturan sarmalayıcı - C++'daki Referans Tipleri için sarmalayıcı."
type: docs
weight: 800
url: /tr/cpp/system.collections/ienumeratorimplreftype/
---
## IEnumeratorImplRefType class


Generic olmayan [IEnumerator](../ienumerator/) uygulamasını generic Iterator [IEnumeratorImplRefType](./) üzerine oluşturan sarmalayıcı - Referans Tipleri için sarmalayıcı.

```cpp
template<typename T>class IEnumeratorImplRefType : public System::Collections::IEnumerator
```


| Parametre | Açıklama |
| --- | --- |
| T | Öğe türü. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_Current](./get_current/)() const override | Geçerli öğeyi alır. |
| [IEnumeratorImplRefType](./ienumeratorimplreftype/)(System::SharedPtr\<System::Collections::Generic::IEnumerator\<System::SharedPtr\<T\>\>\>) | sarmalayıcı yapıcı |
| [MoveNext](./movenext/)() override | İteratörü bir sonraki öğeye taşır. Daha önce hiçbir öğe referans alınmamışsa, referansı mevcut ilk öğeye ayarlar. Eğer konteyner sonuna gelinmişse, hiçbir şey yapmaz. |

## Ayrıca Bakınız

* Class [IEnumerator](../ienumerator/)
* Namespace [System::Collections](../)
* Library [Aspose.Font for C++](../../)
