---
title: "System::Buffers::IBufferWriter Klasse"
linktitle: "IBufferWriter"
second_title: "Aspose.Font für C++"
description: "System::Buffers::IBufferWriter Klasse. Stellt ein Datensenkenziel dar, in das ein Verbraucher Daten schreiben kann. Objekte dieser Klasse sollten ausschließlich mit der Funktion System::MakeObject() alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 400
url: /de/cpp/system.buffers/ibufferwriter/
---
## IBufferWriter class


Stellt ein Datensenkenziel dar, in das ein Verbraucher Daten schreiben kann. Objekte dieser Klasse sollten ausschließlich mit der Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erzeugen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
template<typename T>class IBufferWriter : public virtual System::Object
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ des vom Writer gehaltenen Elements. |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| virtual [Advance](./advance/)(int32_t) | Benachrichtigt die [IBufferWriter](./)-Implementierung, dass **count** Elemente in die Ausgabe geschrieben wurden. |
| virtual [GetMemory](./getmemory/)(int32_t) | Gibt ein [Memory](../../system/memory/) zurück, das beschrieben werden kann und garantiert mindestens **sizeHint** Elemente enthält. |
| virtual [GetSpan](./getspan/)(int32_t) | Gibt ein [Span](../../system/span/) zurück, das beschrieben werden kann und garantiert mindestens **sizeHint** Elemente enthält. |

## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
