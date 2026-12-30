---
title: "System::BitConverter::ToString metodu"
linktitle: "ToString"
second_title: "Aspose.Font C++ için"
description: "System::BitConverter::ToString metodu. Belirtilen bayt dizisinin tüm değerlerini onaltılık dize temsiline dönüştürür. Onaltılık gösterimde kullanılacak harflerin büyük/küçük olması ve komşu bayt çiftleri arasına eklenecek ayraç, C++'da ilgili argümanlarla belirtilir."
type: docs
weight: 1200
url: /tr/cpp/system/bitconverter/tostring/
---
## BitConverter::ToString(const ArrayPtr\<uint8_t\>\&, bool, const String\&) method


Belirtilen bayt dizisinin tüm değerlerini onların onaltılık dize temsiline dönüştürür. Onaltılık gösterimde kullanılacak harflerin büyük/küçük harf durumu ve komşu bayt çiftleri arasına eklenen ayırıcı, ilgili argümanlar aracılığıyla belirtilir.

```cpp
static String System::BitConverter::ToString(const ArrayPtr<uint8_t> &value, bool uppercase=true, const String &separator=u"-")
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const ArrayPtr\<uint8_t\>\& | Dönüştürülecek baytları içeren [Array](../../array/) |
| büyük harf | bool | Sonuçta oluşan onaltılık temsilde kullanılacak harflerin büyük/küçük durumunu belirtir |
| ayırıcı | const String\& | Sonuç dizesinde komşu bayt çiftleri arasına eklenen ayırıcı olarak kullanılan bir dize |

### ReturnValue

[String](../../string/) containing hexadecimal representation of the specified byte array

## Ayrıca Bakınız

* Class [String](../../string/)
* Typedef [ArrayPtr](../../arrayptr/)
* Class [BitConverter](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## BitConverter::ToString(const ArrayPtr\<uint8_t\>\&, int) method


Belirtilen bayt dizisinin değerlerini, belirtilen indeks'ten başlayarak onların onaltılık dize temsiline dönüştürür.

```cpp
static String System::BitConverter::ToString(const ArrayPtr<uint8_t> &value, int startIndex)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const ArrayPtr\<uint8_t\>\& | Dönüştürülecek baytları içeren [Array](../../array/) |
| startIndex | int | [Index](../../index/) belirtilen dizide dönüştürmeye başlanacak konum |

### ReturnValue

[String](../../string/) containing hexadecimal representation of the specified range of elements of the specified array

## Ayrıca Bakınız

* Class [String](../../string/)
* Typedef [ArrayPtr](../../arrayptr/)
* Class [BitConverter](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## BitConverter::ToString(const ArrayPtr\<uint8_t\>\&, int, int) method


Belirtilen bayt dizisinin bir değer aralığını onların onaltılık dize temsiline dönüştürür.

```cpp
static String System::BitConverter::ToString(const ArrayPtr<uint8_t> &value, int startIndex, int length)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const ArrayPtr\<uint8_t\>\& | Dönüştürülecek baytları içeren [Array](../../array/) |
| startIndex | int | [Index](../../index/) belirtilen dizide dönüştürülecek bayt dizisi öğelerinin aralığının başladığı konum |
| uzunluk | int | Dönüştürülecek bayt dizisi öğelerinin aralığının uzunluğu |

### ReturnValue

[String](../../string/) containing hexadecimal representation of the specified range of elements of the specified array

## Ayrıca Bakınız

* Class [String](../../string/)
* Typedef [ArrayPtr](../../arrayptr/)
* Class [BitConverter](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
