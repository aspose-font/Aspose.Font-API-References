---
title: "System::String::Join metodu"
linktitle: "Birleştir"
second_title: "Aspose.Font C++ için"
description: "System::String::Join yöntemi. Dizi elemanlarını C++'ta ayırıcı olarak string kullanarak birleştirir."
type: docs
weight: 7400
url: /tr/cpp/system/string/join/
---
## String::Join(const String\&, const ArrayPtr\<SharedPtr\<Object\>\>\&) method


Diziyi ayırıcı olarak dize kullanarak birleştirir.

```cpp
static String System::String::Join(const String &separator, const ArrayPtr<SharedPtr<Object>> &parts)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| separator | const String\& | [String](../) birleştirirken dizi elemanları arasına koymak için. |
| parts | const ArrayPtr\<SharedPtr\<Object\>\>\& | [Array](../../array/) birleştirilecek parçalar. |

### ReturnValue

[String](../) representing joint elements.

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [SharedPtr](../../sharedptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Join(const String\&, const ArrayPtr\<String\>\&, int, int) method


Diziyi ayırıcı olarak dize kullanarak birleştirir.

```cpp
static String System::String::Join(const String &separator, const ArrayPtr<String> &parts, int startIndex=0, int count=-1)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| separator | const String\& | [String](../) birleştirirken dizi elemanları arasına koymak için. |
| parts | const ArrayPtr\<String\>\& | [Array](../../array/) birleştirilecek parçalar. |
| startIndex | int | Birleştirmeye başlanacak dizi içindeki ilk indeks. |
| sayım | int | Birleştirilecek dizi elemanlarının sayısı. -1, 'dizi sonuna kadar' anlamına gelir. |

### ReturnValue

[String](../) representing joint array elements.

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Join(const String\&, const SharedPtr\<System::Collections::Generic::IEnumerable\<String\>\>\&) method


Diziyi ayırıcı olarak dize kullanarak birleştirir.

```cpp
static String System::String::Join(const String &separator, const SharedPtr<System::Collections::Generic::IEnumerable<String>> &parts)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| separator | const String\& | [String](../) birleştirirken dizi elemanları arasına koymak için. |
| parçalar | const SharedPtr\<System::Collections::Generic::IEnumerable\<String\>\>\& | - parçalar enumerable nesnesi |

### ReturnValue

[String](../) representing joint elements.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../sharedptr/)
* Class [IEnumerable](../../../system.collections.generic/ienumerable/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Join(const String\&, const System::Details::ArrayView\<String\>\&, int, int) method


Diziyi ayırıcı olarak dize kullanarak birleştirir.

```cpp
static String System::String::Join(const String &separator, const System::Details::ArrayView<String> &parts, int startIndex=0, int count=-1)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| separator | const String\& | [String](../) birleştirirken dizi elemanları arasına koymak için. |
| parçalar | const System::Details::ArrayView\<String\>\& | Birleştirilecek parçaların ArrayView'ı. |
| startIndex | int | Birleştirmeye başlanacak dizi içindeki ilk indeks. |
| sayım | int | Birleştirilecek dizi elemanlarının sayısı. -1, 'dizi sonuna kadar' anlamına gelir. |

### ReturnValue

[String](../) representing joint array elements.

## Ayrıca Bakınız

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
