---
title: "System::String::IndexOfAny yöntemi"
linktitle: "IndexOfAny"
second_title: "Aspose.Font C++ için"
description: "System::String::IndexOfAny yöntemi. C++'ta karakter ileri araması."
type: docs
weight: 1600
url: /tr/cpp/system/string/indexofany/
---
## String::IndexOfAny(char_t, int) const method


Karakter ileri arama.

```cpp
int System::String::IndexOfAny(char_t c, int startIndex=0) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| c | char_t | Aranacak karakter. |
| startIndex | int | [Index](../../index/) aramaya başlanacak konum. |

### ReturnValue

[Index](../../index/) of first character position since startIndex or -1 if not found.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const ArrayPtr\<char_t\>\&) const method


Geçilen karakterlerden herhangi birini bütün dizede arar. İlk dize karakterini anyOf içindeki tüm karakterlerle karşılaştırır, ardından ikinci karakteri ve böyle devam eder. Hedef karakterlerden herhangi biriyle eşleşen ilk karakterin indeksini döndürür.

```cpp
int System::String::IndexOfAny(const ArrayPtr<char_t> &anyOf) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) aranacak karakterler. Sıra önemli değildir. |

### ReturnValue

[Index](../../index/) of the first matching character or -1 if not found.

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const ArrayPtr\<char_t\>\&, int32_t) const method


Geçilen karakterlerden herhangi birini alt dizede arar. İlk dize karakterini anyOf içindeki tüm karakterlerle karşılaştırır, ardından ikinci karakteri ve böyle devam eder. Hedef karakterlerden herhangi biriyle eşleşen ilk karakterin indeksini döndürür.

```cpp
int System::String::IndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) aranacak karakterler. Sıra önemli değildir. |
| startindex | int32_t | [Index](../../index/) aramaya başlanacak indeks. |

### ReturnValue

[Index](../../index/) of the first matching character or -1 if not found.

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const ArrayPtr\<char_t\>\&, int32_t, int32_t) const method


Geçilen karakterlerden herhangi birini alt dizede arar. İlk dize karakterini anyOf içindeki tüm karakterlerle karşılaştırır, ardından ikinci karakteri ve böyle devam eder. Hedef karakterlerden herhangi biriyle eşleşen ilk karakterin indeksini döndürür.

```cpp
int System::String::IndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex, int32_t count) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) aranacak karakterler. Sıra önemli değildir. |
| startindex | int32_t | [Index](../../index/) aramaya başlanacak indeks. |
| sayım | int32_t | Aranacak karakter sayısı. |

### ReturnValue

[Index](../../index/) of the first matching character or -1 if not found.

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const String\&, int) const method


Dolayısıyla bu içinde str'nin tüm karakterlerini arar. İlk karakter bulunursa konumu döndürülür, aksi takdirde ikinci karakteri ve böyle devam eder.

```cpp
int System::String::IndexOfAny(const String &str, int startIndex=0) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| str | const String\& | [String](../) aranacak karakterler. Karakterlerin sırası önemlidir. |
| startIndex | int | Aramaya başlanacak konum. |

### ReturnValue

[Index](../../index/) of first found character or -1 if none is found.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
