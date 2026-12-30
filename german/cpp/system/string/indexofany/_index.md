---
title: "System::String::IndexOfAny Methode"
linktitle: "IndexOfAny"
second_title: "Aspose.Font für C++"
description: "System::String::IndexOfAny Methode. Vorwärtsnachschlagen von Zeichen in C++."
type: docs
weight: 1600
url: /de/cpp/system/string/indexofany/
---
## String::IndexOfAny(char_t, int) const method


Vorwärtsnachschlagen eines Zeichens.

```cpp
int System::String::IndexOfAny(char_t c, int startIndex=0) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| c | char_t | Zu suchendes Zeichen. |
| startIndex | int | [Index](../../index/) zum Starten der Suche bei. |

### ReturnValue

[Index](../../index/) of first character position since startIndex or -1 if not found.

## Siehe auch

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const ArrayPtr\<char_t\>\&) const method


Sucht nach beliebigen der übergebenen Zeichen im gesamten String. Vergleicht das erste Zeichen des Strings mit allen Zeichen in anyOf, dann das zweite usw. Gibt den Index des ersten Zeichens zurück, das eines der Zielzeichen entspricht.

```cpp
int System::String::IndexOfAny(const ArrayPtr<char_t> &anyOf) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) von Zeichen, nach denen gesucht werden soll. Die Reihenfolge ist unwichtig. |

### ReturnValue

[Index](../../index/) of the first matching character or -1 if not found.

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const ArrayPtr\<char_t\>\&, int32_t) const method


Sucht nach beliebigen der übergebenen Zeichen im Teilstring. Vergleicht das erste Zeichen des Strings mit allen Zeichen in anyOf, dann das zweite usw. Gibt den Index des ersten Zeichens zurück, das eines der Zielzeichen entspricht.

```cpp
int System::String::IndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) von Zeichen, nach denen gesucht werden soll. Die Reihenfolge ist unwichtig. |
| startindex | int32_t | [Index](../../index/) ab dem die Suche beginnen soll. |

### ReturnValue

[Index](../../index/) of the first matching character or -1 if not found.

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const ArrayPtr\<char_t\>\&, int32_t, int32_t) const method


Sucht nach beliebigen der übergebenen Zeichen im Teilstring. Vergleicht das erste Zeichen des Strings mit allen Zeichen in anyOf, dann das zweite usw. Gibt den Index des ersten Zeichens zurück, das eines der Zielzeichen entspricht.

```cpp
int System::String::IndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex, int32_t count) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) von Zeichen, nach denen gesucht werden soll. Die Reihenfolge ist unwichtig. |
| startindex | int32_t | [Index](../../index/) ab dem die Suche beginnen soll. |
| Anzahl | int32_t | Anzahl der zu durchsuchenden Zeichen. |

### ReturnValue

[Index](../../index/) of the first matching character or -1 if not found.

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::IndexOfAny(const String\&, int) const method


Sucht folglich nach allen Zeichen von str in diesem. Wird das erste Zeichen gefunden, wird seine Position zurückgegeben, andernfalls wird das zweite Zeichen usw. gesucht.

```cpp
int System::String::IndexOfAny(const String &str, int startIndex=0) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| str | const String\& | [String](../) von Zeichen, nach denen gesucht werden soll. Die Reihenfolge der Zeichen ist wichtig. |
| startIndex | int | Position, ab der die Suche gestartet werden soll. |

### ReturnValue

[Index](../../index/) of first found character or -1 if none is found.

## Siehe auch

* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
