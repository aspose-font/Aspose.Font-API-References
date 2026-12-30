---
title: "System::String::Join‑metod"
linktitle: "Join"
second_title: "Aspose.Font för C++"
description: "System::String::Join‑metod. Slår ihop en array med strängen som avgränsare i C++."
type: docs
weight: 7400
url: /sv/cpp/system/string/join/
---
## String::Join(const String\&, const ArrayPtr\<SharedPtr\<Object\>\>\&) method


Sammanfogar array med strängen som separator.

```cpp
static String System::String::Join(const String &separator, const ArrayPtr<SharedPtr<Object>> &parts)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| separator | const String\& | [String](../) att placera mellan array‑element när de slås ihop. |
| parts | const ArrayPtr\<SharedPtr\<Object\>\>\& | [Array](../../array/) med delar att slå ihop. |

### ReturnValue

[String](../) representing joint elements.

## Se även

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [SharedPtr](../../sharedptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Join(const String\&, const ArrayPtr\<String\>\&, int, int) method


Sammanfogar array med strängen som separator.

```cpp
static String System::String::Join(const String &separator, const ArrayPtr<String> &parts, int startIndex=0, int count=-1)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| separator | const String\& | [String](../) att placera mellan array‑element när de slås ihop. |
| parts | const ArrayPtr\<String\>\& | [Array](../../array/) med delar att slå ihop. |
| startIndex | int | Första index i arrayen att börja slå ihop från. |
| count | int | Antal array‑element att slå ihop. -1 betyder 'tills arrayen slutar'. |

### ReturnValue

[String](../) representing joint array elements.

## Se även

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Join(const String\&, const SharedPtr\<System::Collections::Generic::IEnumerable\<String\>\>\&) method


Sammanfogar array med strängen som separator.

```cpp
static String System::String::Join(const String &separator, const SharedPtr<System::Collections::Generic::IEnumerable<String>> &parts)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| separator | const String\& | [String](../) att placera mellan array‑element när de slås ihop. |
| delar | const SharedPtr\<System::Collections::Generic::IEnumerable\<String\>\>\& | - enumerable‑objekt för delar |

### ReturnValue

[String](../) representing joint elements.

## Se även

* Typedef [SharedPtr](../../sharedptr/)
* Class [IEnumerable](../../../system.collections.generic/ienumerable/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::Join(const String\&, const System::Details::ArrayView\<String\>\&, int, int) method


Sammanfogar array med strängen som separator.

```cpp
static String System::String::Join(const String &separator, const System::Details::ArrayView<String> &parts, int startIndex=0, int count=-1)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| separator | const String\& | [String](../) att placera mellan array‑element när de slås ihop. |
| delar | const System::Details::ArrayView\<String\>\& | ArrayView av delar att sammanfoga. |
| startIndex | int | Första index i arrayen att börja slå ihop från. |
| count | int | Antal array‑element att slå ihop. -1 betyder 'tills arrayen slutar'. |

### ReturnValue

[String](../) representing joint array elements.

## Se även

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
