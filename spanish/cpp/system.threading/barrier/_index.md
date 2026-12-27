---
title: "System::Threading::Barrier class"
linktitle: "Barrier"
second_title: "Aspose.Font para C++"
description: "System::Threading::Barrier class. Permite que varios hilos se sincronicen en una frontera de fase. Los objetos de esta clase solo deben asignarse usando System::MakeObject() en C++."
type: docs
weight: 200
url: /es/cpp/system.threading/barrier/
---
## Barrier class


Permite que varios hilos se sincronicen en una frontera de fase. Los objetos de esta clase solo deben asignarse usando [System::MakeObject()](../../system/makeobject/).

```cpp
class Barrier : public System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| explicit [Barrier](./barrier/)(int) |  |
| [get_CurrentPhaseNumber](./get_currentphasenumber/)() const | Número de la fase actual (comienza en 0; .NET usa un valor de 64 bits). |
| [get_ParticipantCount](./get_participantcount/)() const | Número de participantes requeridos por fase. |
| [get_ParticipantsRemaining](./get_participantsremaining/)() const | Participantes que aún no han llegado en la fase actual. |
| [SignalAndWait](./signalandwait/)() | Señala la llegada y bloquea hasta que todos los participantes lleguen. |
| [SignalAndWait](./signalandwait/)(int) | Señala la llegada y bloquea hasta que todos lleguen o expire el tiempo de espera. |
## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
