---
title: "Classe System::ComponentModel::BackgroundWorker"
linktitle: "BackgroundWorker"
second_title: "Aspose.Font pour C++"
description: "Classe System::ComponentModel::BackgroundWorker. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject(). Ne créez jamais d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des fautes d'assertion. Enveloppez toujours cette classe dans un pointeur System::SmartPtr et utilisez ce pointeur pour le transmettre aux fonctions en tant qu'argument en C++."
type: docs
weight: 200
url: /fr/cpp/system.componentmodel/backgroundworker/
---
## BackgroundWorker class


Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/). Ne créez jamais d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des fautes d'assertion. Enveloppez toujours cette classe dans un pointeur [System::SmartPtr](../../system/smartptr/) et utilisez ce pointeur pour le transmettre aux fonctions en tant qu'argument.

```cpp
class BackgroundWorker : public System::ComponentModel::Component
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [BackgroundWorker](./backgroundworker/)() | Informations RTTI. |
| [get_WorkerReportsProgress](./get_workerreportsprogress/)() const | Obtient une valeur indiquant si le [System::ComponentModel::BackgroundWorker](./) peut signaler des mises à jour de progression. |
| [ReportProgress](./reportprogress/)(int) | Déclenche l'événement [System::ComponentModel::BackgroundWorker::ProgressChanged](./progresschanged/). |
| [ReportProgress](./reportprogress/)(int, const System::SharedPtr\<System::Object\>\&) | Déclenche l'événement [System::ComponentModel::BackgroundWorker::ProgressChanged](./progresschanged/) avec l'objet userState. |
| [RunWorkerAsync](./runworkerasync/)() | Démarre l'exécution d'une opération en arrière-plan. |
| [RunWorkerAsync](./runworkerasync/)(const System::SharedPtr\<System::Object\>\&) | Démarre l'exécution d'une opération en arrière-plan. |
| [set_WorkerReportsProgress](./set_workerreportsprogress/)(bool) | Définit une valeur indiquant si le [System::ComponentModel::BackgroundWorker](./) peut signaler des mises à jour de progression. |
| [~BackgroundWorker](./~backgroundworker/)() | Destructeur. |
## Champs

| Champ | Description |
| --- | --- |
| [DoWork](./dowork/) | Se produit lorsque [System::ComponentModel::BackgroundWorker::RunWorkerAsync](./runworkerasync/) est appelé. |
| [ProgressChanged](./progresschanged/) | Se produit lorsque [System::ComponentModel::BackgroundWorker::ReportProgress(int)](./reportprogress/) est appelé. |
| [RunWorkerCompleted](./runworkercompleted/) | Se produit lorsque l'opération en arrière-plan est terminée, a été annulée ou a levé une exception. |
## Voir aussi

* Class [Component](../component/)
* Namespace [System::ComponentModel](../)
* Library [Aspose.Font for C++](../../)
