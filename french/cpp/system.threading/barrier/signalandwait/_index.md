---
title: "System::Threading::Barrier::SignalAndWait méthode"
linktitle: "SignalAndWait"
second_title: "Aspose.Font pour C++"
description: "System::Threading::Barrier::SignalAndWait méthode. Signale l'arrivée et bloque jusqu'à ce que tous les participants arrivent en C++."
type: docs
weight: 500
url: /fr/cpp/system.threading/barrier/signalandwait/
---
## Barrier::SignalAndWait() method


Signale l'arrivée et bloque jusqu'à ce que tous les participants arrivent.

```cpp
void System::Threading::Barrier::SignalAndWait()
```

## Voir aussi

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Barrier::SignalAndWait(int) method


Signale l'arrivée et bloque jusqu'à ce que tous arrivent ou que le délai d'attente expire.

```cpp
bool System::Threading::Barrier::SignalAndWait(int millisecondsTimeout)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| millisecondsTimeout | int | [Timeout](../../timeout/) en ms, ou -1 pour attendre indéfiniment. |

### ReturnValue

Vrai si la phase est terminée, faux en cas de dépassement de délai. En cas de dépassement de délai, l'arrivée de l'appelant est annulée.

## Voir aussi

* Class [Barrier](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
