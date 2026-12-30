---
title: "System::Threading::Barrier classe"
linktitle: "Barrier"
second_title: "Aspose.Font per C++"
description: "System::Threading::Barrier classe. Consente a più thread di sincronizzarsi a una barriera di fase. Gli oggetti di questa classe dovrebbero essere allocati solo usando System::MakeObject() in C++."
type: docs
weight: 200
url: /it/cpp/system.threading/barrier/
---
## Barrier class


Consente a più thread di sincronizzarsi a una barriera di fase. Gli oggetti di questa classe dovrebbero essere allocati solo usando [System::MakeObject()](../../system/makeobject/).

```cpp
class Barrier : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| explicit [Barrier](./barrier/)(int) |  |
| [get_CurrentPhaseNumber](./get_currentphasenumber/)() const | Numero della fase corrente (inizia a 0; .NET utilizza un valore a 64 bit). |
| [get_ParticipantCount](./get_participantcount/)() const | Numero di partecipanti richiesti per fase. |
| [get_ParticipantsRemaining](./get_participantsremaining/)() const | Partecipanti che non sono ancora arrivati nella fase corrente. |
| [SignalAndWait](./signalandwait/)() | Segnala l'arrivo e blocca fino a quando tutti i partecipanti arrivano. |
| [SignalAndWait](./signalandwait/)(int) | Segnala l'arrivo e blocca fino a quando tutti arrivano o il timeout scade. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
