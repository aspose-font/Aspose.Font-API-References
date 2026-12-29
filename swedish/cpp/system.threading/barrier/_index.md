---
title: "System::Threading::Barrier-klass"
linktitle: "Barriär"
second_title: "Aspose.Font för C++"
description: "System::Threading::Barrier-klass. Gör det möjligt för flera trådar att synkronisera vid en fasgräns. Objekt av denna klass bör endast allokeras med System::MakeObject() i C++."
type: docs
weight: 200
url: /sv/cpp/system.threading/barrier/
---
## Barrier class


Gör det möjligt för flera trådar att synkronisera vid en fasgräns. Objekt av denna klass bör endast allokeras med [System::MakeObject()](../../system/makeobject/).

```cpp
class Barrier : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| explicit [Barrier](./barrier/)(int) |  |
| [get_CurrentPhaseNumber](./get_currentphasenumber/)() const | Nummer på den aktuella fasen (börjar på 0; .NET använder ett 64-bitars värde). |
| [get_ParticipantCount](./get_participantcount/)() const | Antal deltagare som krävs per fas. |
| [get_ParticipantsRemaining](./get_participantsremaining/)() const | Deltagare som ännu inte har anlänt i den aktuella fasen. |
| [SignalAndWait](./signalandwait/)() | Signaliserar ankomst och blockerar tills alla deltagare har anlänt. |
| [SignalAndWait](./signalandwait/)(int) | Signaliserar ankomst och blockerar tills alla har anlänt eller tidsgränsen löper ut. |
## Se även

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
