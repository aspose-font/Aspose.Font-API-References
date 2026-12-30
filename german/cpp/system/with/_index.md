---
title: "System::With-Methode"
linktitle: "With"
second_title: "Aspose.Font für C++"
description: "System::With-Methode. Klont das Referenz-Record und wendet den Initialisierungs-Funktor darauf an in C++."
type: docs
weight: 42200
url: /de/cpp/system/with/
---
## System::With(const SharedPtr\<T\>\&, const A\&) method


Klont das Referenz-Record und wendet den Initialisierungs-Funktor darauf an.

```cpp
template<typename T,typename A> SharedPtr<T> System::With(const SharedPtr<T> &record, const A &initializer)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Record-Typ zum Klonen. |
| A | Typ des Initialisierungs-Funktors. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| record | const SharedPtr\<T\>\& | Gemeinsamer Zeiger auf das zu klonende und zu initialisierende Objekt. |
| initializer | const A\& | Auf das geklonte Record angewendeter Initialisierungs-Funktor. |

### ReturnValue

Gemeinsamer Zeiger auf das geklonte Record.

## Siehe auch

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::With(const T\&, const A\&) method


Kopiert das Struktur-Record und wendet den Initialisierungs-Funktor darauf an.

```cpp
template<typename T,typename A> T System::With(const T &record, const A &initializer)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Record-Typ zum Kopieren. |
| A | Typ des Initialisierungs-Funktors. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| record | const T\& | Record zum Kopieren und Initialisieren. |
| initializer | const A\& | Auf die Kopie des Records angewendeter Initialisierungs-Funktor. |

### ReturnValue

Kopiertes Record.

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
