---
title: "System::Threading::Barrier classe"
linktitle: "Barrier"
second_title: "Aspose.Font pour C++"
description: "System::Threading::Barrier classe. Permet à plusieurs threads de se synchroniser à une frontière de phase. Les objets de cette classe ne doivent être alloués qu'en utilisant System::MakeObject() en C++."
type: docs
weight: 200
url: /fr/cpp/system.threading/barrier/
---
## Barrier class


Permet à plusieurs threads de se synchroniser à une frontière de phase. Les objets de cette classe ne doivent être alloués qu'en utilisant [System::MakeObject()](../../system/makeobject/).

```cpp
class Barrier : public System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| explicit [Barrier](./barrier/)(int) |  |
| [get_CurrentPhaseNumber](./get_currentphasenumber/)() const | Nombre de la phase actuelle (commence à 0 ; .NET utilise une valeur sur 64 bits). |
| [get_ParticipantCount](./get_participantcount/)() const | Nombre de participants requis par phase. |
| [get_ParticipantsRemaining](./get_participantsremaining/)() const | Participants qui ne sont pas encore arrivés dans la phase actuelle. |
| [SignalAndWait](./signalandwait/)() | Signale l'arrivée et bloque jusqu'à ce que tous les participants arrivent. |
| [SignalAndWait](./signalandwait/)(int) | Signale l'arrivée et bloque jusqu'à ce que tous arrivent ou que le délai d'attente expire. |
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
