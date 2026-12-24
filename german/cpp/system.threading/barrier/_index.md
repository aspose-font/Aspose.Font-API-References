---
title: "System::Threading::Barrier Klasse"
linktitle: "Barrier"
second_title: "Aspose.Font für C++"
description: "System::Threading::Barrier Klasse. Ermöglicht mehreren Threads, an einer Phasengrenze zu synchronisieren. Objekte dieser Klasse sollten nur mit System::MakeObject() in C++ zugewiesen werden."
type: docs
weight: 200
url: /de/cpp/system.threading/barrier/
---
## Barrier class


Ermöglicht mehreren Threads, an einer Phasengrenze zu synchronisieren. Objekte dieser Klasse sollten nur über [System::MakeObject()](../../system/makeobject/) zugewiesen werden.

```cpp
class Barrier : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| explicit [Barrier](./barrier/)(int) |  |
| [get_CurrentPhaseNumber](./get_currentphasenumber/)() const | Nummer der aktuellen Phase (beginnt bei 0; .NET verwendet einen 64‑Bit‑Wert). |
| [get_ParticipantCount](./get_participantcount/)() const | Anzahl der pro Phase erforderlichen Teilnehmer. |
| [get_ParticipantsRemaining](./get_participantsremaining/)() const | Teilnehmer, die noch nicht in der aktuellen Phase angekommen sind. |
| [SignalAndWait](./signalandwait/)() | Signalisiert das Ankommen und blockiert, bis alle Teilnehmer angekommen sind. |
| [SignalAndWait](./signalandwait/)(int) | Signalisiert das Ankommen und blockiert, bis alle angekommen sind oder die Zeitüberschreitung eintritt. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
