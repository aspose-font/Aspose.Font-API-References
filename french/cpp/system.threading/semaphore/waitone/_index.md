---
title: "méthode WaitOne de System::Threading::Semaphore"
linktitle: "WaitOne"
second_title: "Aspose.Font pour C++"
description: "méthode WaitOne de System::Threading::Semaphore. Verrouille le sémaphore. Effectue une attente illimitée si nécessaire en C++."
type: docs
weight: 500
url: /fr/cpp/system.threading/semaphore/waitone/
---
## Semaphore::WaitOne() method


Verrouille le sémaphore. Effectue une attente illimitée si nécessaire.

```cpp
virtual bool System::Threading::Semaphore::WaitOne() override
```


### ReturnValue

Retourne toujours true car il ne retourne pas tant que le sémaphore n'est pas verrouillé.

## Voir aussi

* Class [Semaphore](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
## Semaphore::WaitOne(int) method


Verrouille le sémaphore. Effectue une attente si nécessaire.

```cpp
virtual bool System::Threading::Semaphore::WaitOne(int millisecondsTimeout) override
```


| Paramètre | Type | Description |
| --- | --- | --- |
| millisecondsTimeout | int | Délai d'attente en millisecondes. |

### ReturnValue

Renvoie true si le sémaphore était verrouillé ou false si le délai d'attente est dépassé.

## Voir aussi

* Class [Semaphore](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
