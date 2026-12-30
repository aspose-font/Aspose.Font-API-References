---
title: "System::String::operator+ yöntemi"
linktitle: "operator+"
second_title: "Aspose.Font C++ için"
description: "System::String::operator+ yöntemi. C++ içinde dizeye karakter ekler."
type: docs
weight: 2900
url: /tr/cpp/system/string/operator+/
---
## String::operator+(char_t) const method


Karakteri dizenin sonuna ekler.

```cpp
String System::String::operator+(char_t x) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| x | char_t | Eklenecek karakter. |

### ReturnValue

[String](../) concatenation result.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::operator+(const String\&) const method


[String](../) concatenation operator.

```cpp
String System::String::operator+(const String &str) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| str | const String\& | [String](../) mevcut olanın sonuna eklemek için. |

### ReturnValue

Birleştirilmiş dize.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::operator+(const T\&) const method


[String](../) concatenation with string literal or character string pointer.

```cpp
template<typename T,std::enable_if_t< IsStringLiteral< T, char_t >::value > *> String System::String::operator+(const T &arg) const
```


| Parametre | Açıklama |
| --- | --- |
| T | Dize sabiti veya karakter dize işaretçisi biçimlerinden biri. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg | const T\& | Mevcut dizeyle birleştirilecek varlık. |

### ReturnValue

Birleştirilmiş dize.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::operator+(const T\&) const method


Değer tipi nesnesinin dize temsilini dize sonuna ekler.

```cpp
template<typename T,std::enable_if_t<!IsSmartPtr< T >::value &&!std::is_scalar< T >::value &&!std::is_array< T >::value > *> String System::String::operator+(const T &value) const
```


| Parametre | Açıklama |
| --- | --- |
| T | [ToString()](../tostring/) çağrısı yapılacak değer tipi. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const T\& | [Object](../../object/) dizeye dönüştürmek için [ToString()](../tostring/) çağrısını kullanmak ve mevcut dizeye eklemek için. |

### ReturnValue

[String](../) concatenation result.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::operator+(const T\&) const method


Referans türü nesnenin dize temsilini dize sonuna ekler.

```cpp
template<typename T,std::enable_if_t< IsSmartPtr< T >::value > *> String System::String::operator+(const T &value) const
```


| Parametre | Açıklama |
| --- | --- |
| T | işaretçi türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | const T\& | [Object](../../object/) dizeye dönüştürmek için [ToString()](../tostring/) çağrısını kullanmak ve mevcut dizeye eklemek için. |

### ReturnValue

[String](../) concatenation result.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::operator+(double) const method


Kayan nokta değerinin dize temsilini dize sonuna ekler.

```cpp
String System::String::operator+(double d) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| d | double | Dizeye dönüştürülüp eklenecek değer. |

### ReturnValue

[String](../) concatenation result.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::operator+(int) const method


Tam sayı değerinin dize temsilini dizenin sonuna ekler.

```cpp
String System::String::operator+(int i) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| i | int | Dizeye dönüştürülmek ve eklenmek için tam sayı değeri. |

### ReturnValue

[String](../) concatenation result.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::operator+(int64_t) const method


Tam sayı değerinin dize temsilini dizenin sonuna ekler.

```cpp
String System::String::operator+(int64_t v) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| v | int64_t | Dizeye dönüştürülmek ve eklenmek için değer. |

### ReturnValue

[String](../) concatenation result.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::operator+(T) const method


Boolean değerinin dize temsilini dize sonuna ekler.

```cpp
template<typename T,std::enable_if_t< std::is_same< T, bool >::value > *> String System::String::operator+(T arg) const
```


| Parametre | Açıklama |
| --- | --- |
| T | Dizeyle birleştirilecek değer tipi. Bool olmalıdır. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg | T | [Boolean](../../boolean/) değeri dizeye dönüştürülmek ve eklenmek için. |

### ReturnValue

[String](../) concatenation result.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::operator+(uint32_t) const method


İşaretsiz tam sayı değerinin dize temsilini dize sonuna ekler.

```cpp
String System::String::operator+(uint32_t i) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| i | uint32_t | Dizeye dönüştürülüp eklenecek değer. |

### ReturnValue

[String](../) concatenation result.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
