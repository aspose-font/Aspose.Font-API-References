---
title: "System::TimeZoneInfo::TransitionTime::CreateFloatingDateRule méthode"
linktitle: "CreateFloatingDateRule"
second_title: "Aspose.Font pour C++"
description: "System::TimeZoneInfo::TransitionTime::CreateFloatingDateRule méthode. Construit une instance de la classe TransitionTime qui représente une règle à date flottante (changement d'heure qui se produit un jour spécifique d'une semaine spécifique d'un mois spécifique) en C++."
type: docs
weight: 1100
url: /fr/cpp/system/timezoneinfo/transitiontime/createfloatingdaterule/
---
## TransitionTime::CreateFloatingDateRule method


Construit une instance de la classe [TransitionTime](../) qui représente une règle à date flottante (changement d'heure qui se produit un jour spécifique d'une semaine spécifique d'un mois spécifique).

```cpp
static TransitionTime System::TimeZoneInfo::TransitionTime::CreateFloatingDateRule(DateTime time_of_day, int month, int week, DayOfWeek day_of_week)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| time_of_day | DateTime | L'heure spécifique à laquelle le changement d'heure se produit. |
| mois | int | Le mois de l'année auquel le changement d'heure se produit. |
| semaine | int | La semaine du mois à laquelle le changement d'heure se produit. |
| day_of_week | DayOfWeek | Le jour de la semaine auquel le changement d'heure se produit. |

### ReturnValue

Une instance de la classe [TransitionTime](../) qui représente le changement d'heure décrit.

## Voir aussi

* Class [DateTime](../../../datetime/)
* Enum [DayOfWeek](../../../dayofweek/)
* Class [TransitionTime](../)
* Class [TimeZoneInfo](../../)
* Namespace [System](../../../)
* Library [Aspose.Font for C++](../../../../)
