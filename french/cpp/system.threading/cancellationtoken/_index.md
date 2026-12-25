---
title: "Classe System::Threading::CancellationToken"
linktitle: "CancellationToken"
second_title: "Aspose.Font pour C++"
description: "Classe System::Threading::CancellationToken. Propage la notification indiquant que les opérations doivent être annulées. Cette classe fournit un mécanisme d’annulation coopérative entre les threads, permettant à un thread d’avertir les autres qu’une opération doit être annulée en C++."
type: docs
weight: 300
url: /fr/cpp/system.threading/cancellationtoken/
---
## CancellationToken class


Propage la notification indiquant que les opérations doivent être annulées. Cette classe fournit un mécanisme d'annulation coopérative entre les threads, permettant à un thread de notifier les autres qu'une opération doit être annulée.

```cpp
class CancellationToken : public System::Details::BoxableObjectBase
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [CancellationToken](./cancellationtoken/)() | Constructeur par défaut. |
| [get_CanBeCanceled](./get_canbecanceled/)() const | Obtient si ce jeton peut être dans l’état annulé. |
| [get_IsCancellationRequested](./get_iscancellationrequested/)() const | Obtient si une annulation a été demandée pour ce jeton. |
| static [get_None](./get_none/)() | Renvoie une valeur [System::Threading::CancellationToken](./) vide. |
| [Register](./register/)(const Action<>\&) const | Enregistre un rappel qui sera invoqué lorsqu’une annulation est demandée. |
| [ThrowIfCancellationRequested](./throwifcancellationrequested/)() const | Lance une OperationCanceledException si une annulation a été demandée. |
## Remarques



Un [CancellationToken](./) ne peut être annulé que via son [CancellationTokenSource](../cancellationtokensource/) associé.

## Voir aussi

* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
