---
title: "System::Decimal::TryParse method"
linktitle: "TryParse"
second_title: "Aspose.Font C++ için"
description: "System::Decimal::TryParse method. C++'ta bir sayının dize temsilini içeren belirtilen dizeyi eşdeğer Decimal değerine dönüştürür."
type: docs
weight: 5800
url: /tr/cpp/system/decimal/tryparse/
---
## Decimal::TryParse(const String\&, Decimal\&) method


Belirtilen dizeyi, bir sayının dize temsilini içeren, eşdeğer bir [Decimal](../) değerine dönüştürür.

```cpp
static bool System::Decimal::TryParse(const String &value, Decimal &result)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const String\& | Dönüştürülecek dize |
| result | Decimal\& | Dönüşüm sonucunun yerleştirileceği bir [Decimal](../) değişkenine referans |

### ReturnValue

Dönüşüm başarılıysa doğru, aksi takdirde - yanlış

## Ayrıca Bakınız

* Class [String](../../string/)
* Class [Decimal](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Decimal::TryParse(const String\&, Globalization::NumberStyles, const SharedPtr\<IFormatProvider\>\&, Decimal\&) method


Sağlanan biçimlendirme bilgileri ve sayı stilini kullanarak bir sayının dize temsilini içeren belirtilen dizeyi eşdeğer bir [Decimal](../) değerine dönüştürür.

```cpp
static bool System::Decimal::TryParse(const String &value, Globalization::NumberStyles styles, const SharedPtr<IFormatProvider> &provider, Decimal &result)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const String\& | Dönüştürülecek dize |
| stil | Globalization::NumberStyles | NumberStyles enum'ının değerlerinin bit düzeyinde bir kombinasyonu, bir sayının dize temsili için izin verilen stili belirtir |
| sağlayıcı | const SharedPtr\<IFormatProvider\>\& | Dize biçim bilgilerini içeren bir nesneye işaretçi |
| sonuç | Decimal\& | Çıktı argümanı; dönüşüm sonucunu içerir |

### ReturnValue

Dönüşüm başarılıysa doğru, aksi takdirde - yanlış

## Ayrıca Bakınız

* Class [String](../../string/)
* Enum [NumberStyles](../../../system.globalization/numberstyles/)
* Typedef [SharedPtr](../../sharedptr/)
* Class [IFormatProvider](../../iformatprovider/)
* Class [Decimal](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
