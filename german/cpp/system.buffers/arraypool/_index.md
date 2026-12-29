---
title: "System::Buffers::ArrayPool Klasse"
linktitle: "ArrayPool"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ArrayPool Klasse. Stellt einen thread-sicheren Pool zum Wiederverwenden verwalteter Array-Instanzen (ArrayPtr<T>) in C++ bereit."
type: docs
weight: 200
url: /de/cpp/system.buffers/arraypool/
---
## ArrayPool class


Stellt einen thread-sicheren Pool zum Wiederverwenden verwalteter Array-Instanzen ([ArrayPtr<T>](../../system/arrayptr/)) bereit.

```cpp
template<typename T>class ArrayPool : public System::Object
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der von gepoolten Arrays gehaltenen Elemente. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| explicit [ArrayPool](./arraypool/)(int32_t, int32_t) | Erstellt eine [ArrayPool](./) Instanz. |
| static [Create](./create/)(int32_t, int32_t) | Erstellt eine neue Pool-Instanz mit benutzerdefinierten Konfigurationsoptionen. |
| static [get_Shared](./get_shared/)() | Ruft die prozessweite gemeinsam genutzte Pool-Instanz ab. Die Instanz wird beim ersten Zugriff lazy erstellt und mit den Standardoptionen konfiguriert. |
| [Rent](./rent/)(int32_t) | Erhält einen Puffer, der mindestens **minimumLength** lang ist. |
| [Return](./return/)(const ArrayPtr\<T\>\&, bool) | Gibt einen zuvor gemieteten Puffer an den Pool zurück. |

## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
