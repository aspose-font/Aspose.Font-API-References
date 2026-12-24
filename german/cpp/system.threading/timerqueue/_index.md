---
title: "System::Threading::TimerQueue Klasse"
linktitle: "TimerQueue"
second_title: "Aspose.Font für C++"
description: "System::Threading::TimerQueue Klasse. Warteschlange, die Timer-Objekte verwaltet. Dies ist nur eine Implementierung. Timer-Objekte registrieren sich dort selbst, Sie müssen dies nicht tun, um sie zu verwenden – verwenden Sie stattdessen die Timer class API. Es handelt sich um einen Singleton-Typ mit Speicherverwaltung über Zugriffs‑Funktion(en). Sie sollten niemals Instanzen davon direkt in C++ erstellen."
type: docs
weight: 1900
url: /de/cpp/system.threading/timerqueue/
---
## TimerQueue class


Warteschlange, die [Timer](../timer/)‑Objekte verwaltet. Dies ist nur eine Implementierung. [Timer](../timer/)‑Objekte registrieren sich dort selbst, Sie müssen dies nicht tun, um sie zu verwenden – verwenden Sie stattdessen die [Timer](../timer/)‑Klassen‑API. Es handelt sich um einen Singleton‑Typ mit Speicherverwaltung über Zugriffs‑Funktion(en). Sie sollten niemals Instanzen davon direkt erstellen.

```cpp
class TimerQueue
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Add](./add/)(Timer *) | Registriert den Timer in der Warteschlange. |
| [Delete](./delete/)(Timer *) | Löscht den Timer aus der Warteschlange. |
| static [GetInstance](./getinstance/)() | Singleton‑Implementierung. |
| static [JoinWorkerThread](./joinworkerthread/)() | Tritt dem Worker‑Thread bei. Wartet bei Bedarf unendlich. |
| [operator=](./operator=/)(const TimerQueue\&) | Kein Kopieren. |
| [TimerQueue](./timerqueue/)(const TimerQueue\&) | Kein Kopieren. |
## Siehe auch

* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
