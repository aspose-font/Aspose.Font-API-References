---
title: "System::Threading::Tasks::ResultValueTask::get_Result Methode"
linktitle: "get_Result"
second_title: "Aspose.Font für C++"
description: "System::Threading::Tasks::ResultValueTask::get_Result Methode. Gibt das Ergebnis der abgeschlossenen Aufgabe in C++ zurück."
type: docs
weight: 900
url: /de/cpp/system.threading.tasks/resultvaluetask/get_result/
---
## ResultValueTask::get_Result method


Gibt das Ergebnis der abgeschlossenen Aufgabe zurück.

```cpp
T System::Threading::Tasks::ResultValueTask<T>::get_Result()
```


### ReturnValue

T Der Ergebniswert.
## Hinweise



Wenn die Aufgabe von einem [ResultTask<T>](../../resulttask/) unterstützt wird, wird diese Methode das Ergebnis abwarten und zwischenspeichern. Nachfolgende Aufrufe geben den zwischengespeicherten Wert zurück, ohne abzuwarten.

## Siehe auch

* Class [ResultValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
