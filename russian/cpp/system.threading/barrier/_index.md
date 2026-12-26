---
title: "System::Threading::Barrier класс"
linktitle: "Barrier"
second_title: "Aspose.Font для C++"
description: "System::Threading::Barrier класс. Позволяет нескольким потокам синхронизироваться на границе фазы. Объекты этого класса должны создаваться только с помощью System::MakeObject() в C++."
type: docs
weight: 200
url: /ru/cpp/system.threading/barrier/
---
## Barrier class


Позволяет нескольким потокам синхронизироваться на границе фазы. Объекты этого класса должны создаваться только с помощью [System::MakeObject()](../../system/makeobject/).

```cpp
class Barrier : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| explicit [Barrier](./barrier/)(int) |  |
| [get_CurrentPhaseNumber](./get_currentphasenumber/)() const | Номер текущей фазы (начинается с 0; .NET использует 64‑битное значение). |
| [get_ParticipantCount](./get_participantcount/)() const | Количество участников, требуемое для каждой фазы. |
| [get_ParticipantsRemaining](./get_participantsremaining/)() const | Участники, которые ещё не пришли в текущую фазу. |
| [SignalAndWait](./signalandwait/)() | Сигнализирует о прибытии и блокирует до тех пор, пока все участники не прибудут. |
| [SignalAndWait](./signalandwait/)(int) | Сигнализирует о прибытии и блокирует до тех пор, пока все не прибудут или не истечёт тайм‑аут. |
## См. также

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
