---
title: "System::Threading::CountdownEvent class"
linktitle: "CountdownEvent"
second_title: "Aspose.Font pour C++"
description: "System::Threading::CountdownEvent class. Bloque les attentes jusqu'à ce que son compteur atteigne zéro. Les objets de cette classe ne doivent être alloués qu'en utilisant System::MakeObject() en C++."
type: docs
weight: 600
url: /fr/cpp/system.threading/countdownevent/
---
## CountdownEvent class


Bloque les attentes jusqu'à ce que son compteur atteigne zéro. Les objets de cette classe ne doivent être alloués qu'en utilisant [System::MakeObject()](../../system/makeobject/).

```cpp
class CountdownEvent : public System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [AddCount](./addcount/)() | Incrémente le compteur ; non autorisé tant que le compteur est à zéro. |
| explicit [CountdownEvent](./countdownevent/)(int) |  |
| [get_CurrentCount](./get_currentcount/)() const | Compteur actuel. |
| [get_InitialCount](./get_initialcount/)() const | Compteur initial fourni lors de la construction. |
| [get_IsSet](./get_isset/)() const | Vrai si le compteur est à zéro. |
| [Reset](./reset/)() | Réinitialise le compteur à initialCount. Non autorisé tant que des attentes existent. |
| [Signal](./signal/)() | Décrémente le compteur ; déclenche l'événement interne lorsqu'il atteint 0. Lève System::InvalidOperationException si déjà à zéro. |
| [SignalAndCheck](./signalandcheck/)() | Signale et, si le compteur devient zéro, renvoie vrai. |
| [Wait](./wait/)(int) | Bloque jusqu'à ce que le compteur atteigne zéro ou que le délai d'attente expire. |
| [Wait](./wait/)() | Bloque indéfiniment jusqu'à ce que le compteur atteigne zéro. |
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
