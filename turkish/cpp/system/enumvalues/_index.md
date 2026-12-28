---
title: "System::EnumValues sınıfı"
linktitle: "EnumValues"
second_title: "Aspose.Font C++ için"
description: "System::EnumValues sınıfı. C++'ta E enum tipinin sabitleri hakkında meta bilgi sağlar."
type: docs
weight: 2500
url: /tr/cpp/system/enumvalues/
---
## EnumValues class


**E** enum tipinin sabitleri hakkında meta bilgi sağlar.

```cpp
template<typename E,class Guard>class EnumValues : public System::EnumValuesBase
```


| Parametre | Açıklama |
| --- | --- |
| E | Sayımın türü |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [EnumValues](./enumvalues/)() | Bir örnek oluşturur. |
| [GetNames](./getnames/)() const override | **E** sayımının tüm adlarını içeren bir dizi döndürür. |
| static [GetNames](../enumvaluesbase/getnames/)(const TypeInfo\&) | Belirtilen bir sayımda sabitlerin adlarını içeren bir dizi alır. |
| [GetUnderlyingType](./getunderlyingtype/)() const override | Belirtilen sayımın temel türünü döndürür. |
| static [GetUnderlyingType](../enumvaluesbase/getunderlyingtype/)(const TypeInfo\&) | Belirtilen sayımın temel türünü döndürür. |
| [GetValueOf](./getvalueof/)(const String\&, bool) const override | Belirtilen ada sahip enum sabitinin kutulanmış değerini döndürür. |
| [GetValueOf](./getvalueof/)(long) const override | Belirtilen değere sahip enum sabitinin kutulanmış değerini döndürür. |
| [GetValues](./getvalues/)() const override | **E** sayımının tüm değerlerini içeren bir dizi döndürür. |
| static [GetValues](../enumvaluesbase/getvalues/)(const TypeInfo\&) | Belirtilen sayım türünün tüm değerlerini içeren bir dizi döndürür. |
| static [Parse](../enumvaluesbase/parse/)(const TypeInfo\&, const String\&, bool) | Belirtilen ada sahip, belirtilen sayım türünün enum sabit değerini temsil eden bir nesne döndürür. |
| static [ToObject](../enumvaluesbase/toobject/)(const TypeInfo\&, uint64_t) | Belirtilen 64 bit işaretsiz tamsayı değerini bir sayım üyesine dönüştürür. |
| static [ToObject](../enumvaluesbase/toobject/)(const TypeInfo\&, const SharedPtr\<Object\>\&) | Belirtilen tamsayı değerine sahip nesneyi bir sayım üyesine dönüştürür. |
| virtual [~EnumValues](./~enumvalues/)() | Yıkıcı. |

## Ayrıca Bakınız

* Class [EnumValuesBase](../enumvaluesbase/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
