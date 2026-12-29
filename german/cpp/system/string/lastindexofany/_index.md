---
title: "System::String::LastIndexOfAny-Methode"
linktitle: "LastIndexOfAny"
second_title: "Aspose.Font für C++"
description: "System::String::LastIndexOfAny-Methode. Durchsucht die gesamte Zeichenkette rückwärts nach einem der übergebenen Zeichen. Vergleicht das letzte Zeichen der Zeichenkette mit allen Zeichen in anyOf, dann das vorherige usw. Gibt den Index des ersten gefundenen Treffers in C++ zurück."
type: docs
weight: 2500
url: /de/cpp/system/string/lastindexofany/
---
## String::LastIndexOfAny(const ArrayPtr\<char_t\>\&) const method


Durchsucht die gesamte Zeichenkette rückwärts nach einem der übergebenen Zeichen. Vergleicht das letzte Zeichen der Zeichenkette mit allen Zeichen in anyOf, dann das vorherige usw. Gibt den Index der ersten gefundenen Übereinstimmung zurück.

```cpp
int System::String::LastIndexOfAny(const ArrayPtr<char_t> &anyOf) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) von Zeichen, nach denen gesucht werden soll. Die Reihenfolge ist unwichtig. |

### ReturnValue

[Index](../../index/) of the last matching character or -1 if not found.

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOfAny(const ArrayPtr\<char_t\>\&, int32_t) const method


Durchsucht den Teilstring rückwärts nach einem der übergebenen Zeichen. Vergleicht das letzte Zeichen des Teilstrings mit allen Zeichen in anyOf, dann das vorherige usw. Gibt den Index der ersten gefundenen Übereinstimmung zurück.

```cpp
int System::String::LastIndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) von Zeichen, nach denen gesucht werden soll. Die Reihenfolge ist unwichtig. |
| startindex | int32_t | [Index](../../index/) ab dem die Suche beginnen soll. |

### ReturnValue

[Index](../../index/) of the last matching character or -1 if not found.

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## String::LastIndexOfAny(const ArrayPtr\<char_t\>\&, int32_t, int32_t) const method


Durchsucht den Teilstring rückwärts nach einem der übergebenen Zeichen. Vergleicht das letzte Zeichen des Teilstrings mit allen Zeichen in anyOf, dann das vorherige usw. Gibt den Index der ersten gefundenen Übereinstimmung zurück.

```cpp
int System::String::LastIndexOfAny(const ArrayPtr<char_t> &anyOf, int32_t startindex, int32_t count) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| anyOf | const ArrayPtr\<char_t\>\& | [Array](../../array/) von Zeichen, nach denen gesucht werden soll. Die Reihenfolge ist unwichtig. |
| startindex | int32_t | [Index](../../index/) ab dem die Suche beginnen soll. |
| Anzahl | int32_t | Anzahl der zu durchsuchenden Zeichen. |

### ReturnValue

[Index](../../index/) of the last matching character or -1 if not found.

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
