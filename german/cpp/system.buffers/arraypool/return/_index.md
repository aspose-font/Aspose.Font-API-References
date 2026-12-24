---
title: "System::Buffers::ArrayPool::Return Methode"
linktitle: "Eingabe"
second_title: "Aspose.Font für C++"
description: "System::Buffers::ArrayPool::Return Methode. Gibt einen zuvor gemieteten Puffer an den Pool zurück in C++."
type: docs
weight: 300
url: /de/cpp/system.buffers/arraypool/return/
---
## ArrayPool::Return method


Gibt einen zuvor gemieteten Puffer an den Pool zurück.

```cpp
void System::Buffers::ArrayPool<T>::Return(const ArrayPtr<T> &array, bool clearArray=false)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| array | const ArrayPtr\<T\>\& | Der zuvor aus [Rent()](../rent/) erhaltene Puffer. |
| clearArray | bool | Wenn true, werden die Pufferinhalte vor dem Poolen gelöscht. |
## Hinweise



Arrays, deren Länge nicht mit der Konfiguration dieses Pools übereinstimmt (z. B. solche, die von [Rent()](../rent/) über m_maxArrayLength hinaus alloziert wurden oder aus einem anderen Pool stammen), werden nicht gepoolt und einfach durch den Referenzzähler‑/ [GC](../../../system/gc/)‑Mechanismus freigegeben.

## Siehe auch

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
