---
title: "System::Buffers::ArrayPool::Return metod"
linktitle: "Retur"
second_title: "Aspose.Font för C++"
description: "System::Buffers::ArrayPool::Return metod. Returnerar en tidigare uthyrd buffer till poolen i C++."
type: docs
weight: 300
url: /sv/cpp/system.buffers/arraypool/return/
---
## ArrayPool::Return method


Returnerar en tidigare uthyrd buffert till poolen.

```cpp
void System::Buffers::ArrayPool<T>::Return(const ArrayPtr<T> &array, bool clearArray=false)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| array | const ArrayPtr\<T\>\& | Bufferten som erhölls tidigare från [Rent()](../rent/). |
| clearArray | bool | Om true rensas bufferinnehållet innan poolning. |
## Anmärkningar



Arrayer vars längd inte matchar denna pools konfiguration (t.ex. de som allokerades av [Rent()](../rent/) utöver m_maxArrayLength, eller kommer från en annan pool) poolas inte och släpps helt enkelt genom referensräkning / [GC](../../../system/gc/)‑mekanismen.

## Se även

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
