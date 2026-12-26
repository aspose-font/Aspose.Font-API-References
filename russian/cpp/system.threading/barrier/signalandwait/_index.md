---
title: "Метод System::Threading::Barrier::SignalAndWait"
linktitle: "SignalAndWait"
second_title: "Aspose.Font для C++"
description: "Метод System::Threading::Barrier::SignalAndWait. Сигнализирует о прибытии и блокирует до тех пор, пока все участники не прибудут в C++."
type: docs
weight: 500
url: /ru/cpp/system.threading/barrier/signalandwait/
---
## Barrier::SignalAndWait() method


Сигнализирует о прибытии и блокирует до тех пор, пока все участники не прибудут.

```cpp
void System::Threading::Barrier::SignalAndWait()
```

## См. также

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Barrier::SignalAndWait(int) method


Сигнализирует о прибытии и блокирует до тех пор, пока все не прибудут или не истечёт тайм‑аут.

```cpp
bool System::Threading::Barrier::SignalAndWait(int millisecondsTimeout)
```


| Параметр | Тип | Описание |
| --- | --- | --- |
| millisecondsTimeout | int | [Timeout](../../timeout/) в мс, или -1 для ожидания бесконечно. |

### ReturnValue

True, если фаза завершена, false при истечении таймаута. При таймауте прибытие вызывающего откатывается.

## См. также

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
