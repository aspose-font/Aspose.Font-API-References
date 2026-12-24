---
title: "Classe System::Threading::ManualResetEventSlim"
linktitle: "ManualResetEventSlim"
second_title: "Aspose.Font pour C++"
description: "Classe System::Threading::ManualResetEventSlim. Un événement manuel léger qui tourne brièvement avant de recourir à l’attente du noyau. Les objets de cette classe ne doivent être alloués qu’en utilisant System::MakeObject(). Ne créez jamais d’instances sur la pile ou via l’opérateur new en C++."
type: docs
weight: 1000
url: /fr/cpp/system.threading/manualreseteventslim/
---
## ManualResetEventSlim class


Un événement manuel léger qui tourne brièvement avant de recourir à l’attente du noyau. Les objets de cette classe ne doivent être alloués qu’en utilisant [System::MakeObject()](../../system/makeobject/). Ne créez jamais d’instances sur la pile ou via l’opérateur new.

```cpp
class ManualResetEventSlim : public System::Object
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [get_IsSet](./get_isset/)() const | Vrai si actuellement signalé. |
| [get_SpinCount](./get_spincount/)() const | Nombre de tours de spin utilisé avant de recourir à l’attente du noyau. |
| [ManualResetEventSlim](./manualreseteventslim/)() | Constructeur par défaut : initialement non signalé, nombre de tours de spin par défaut. |
| explicit [ManualResetEventSlim](./manualreseteventslim/)(bool) |  |
| [ManualResetEventSlim](./manualreseteventslim/)(bool, int) |  |
| [Reset](./reset/)() | Réinitialise l’état à non signalé. |
| [Set](./set/)() | Définit l’état à signalé et libère tous les threads en attente. |
| [Wait](./wait/)(int) | Bloque jusqu’à ce que le signal soit reçu ou que le délai d’attente expire. |
| [Wait](./wait/)() | Bloque indéfiniment jusqu’à ce que le signal soit reçu. |
## Voir aussi

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
