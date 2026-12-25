---
title: "Classe System::Timers::Timer"
linktitle: "Timer"
second_title: "Aspose.Font pour C++"
description: "Classe System::Timers::Timer. Minuteur qui appelle le délégué en boucle en C++."
type: docs
weight: 200
url: /fr/cpp/system.timers/timer/
---
## Timer class


[Timer](./) that calls delegate in a loop.

```cpp
class Timer : public System::ComponentModel::Component
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [Close](./close/)() | Arrête le minuteur, libère les ressources allouées. |
| [Dispose](./dispose/)() | Arrête le minuteur, libère les ressources allouées. |
| [get_AutoReset](./get_autoreset/)() const | Vérifie si le minuteur est en mode réinitialisation automatique. |
| [get_Enabled](./get_enabled/)() const | Vérifie si le minuteur est actif. |
| [get_Interval](./get_interval/)() const | Obtient l'intervalle du minuteur. |
| [get_IsStopped](./get_isstopped/)() const | Vérifie si le minuteur est arrêté. |
| [set_AutoReset](./set_autoreset/)(bool) | Définit le minuteur en mode réinitialisation automatique ou le désactive. |
| [set_Enabled](./set_enabled/)(bool) | Démarre ou arrête le minuteur. Démarrer le minuteur ne redémarre pas le comptage du temps si le minuteur est déjà en cours d'exécution. |
| [set_Interval](./set_interval/)(double) | Définit l'intervalle du minuteur. |
| [Start](./start/)() | Démarre le minuteur. Ne redémarre pas le comptage du temps si le minuteur est déjà en cours d'exécution. |
| [Stop](./stop/)() | Arrête le minuteur. |
| [Timer](./timer/)() | Informations RTTI. |
| [Timer](./timer/)(double) | Construit un minuteur arrêté avec l'intervalle spécifié. |
## Champs

| Champ | Description |
| --- | --- |
| [Elapsed](./elapsed/) | Fonction de rappel à appeler par le minuteur. |
## Voir aussi

* Class [Component](../../system.componentmodel/component/)
* Namespace [System::Timers](../)
* Library [Aspose.Font for C++](../../)
