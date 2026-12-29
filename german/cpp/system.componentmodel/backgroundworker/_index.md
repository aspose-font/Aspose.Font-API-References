---
title: "System::ComponentModel::BackgroundWorker Klasse"
linktitle: "BackgroundWorker"
second_title: "Aspose.Font für C++"
description: "System::ComponentModel::BackgroundWorker Klasse. Objekte dieser Klasse sollten nur über die Funktion System::MakeObject() alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr-Zeiger ein und verwenden Sie diesen Zeiger, um sie als Argument an Funktionen zu übergeben in C++."
type: docs
weight: 200
url: /de/cpp/system.componentmodel/backgroundworker/
---
## BackgroundWorker class


Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class BackgroundWorker : public System::ComponentModel::Component
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [BackgroundWorker](./backgroundworker/)() | RTTI-Informationen. |
| [get_WorkerReportsProgress](./get_workerreportsprogress/)() const | Gibt einen Wert zurück, der angibt, ob der [System::ComponentModel::BackgroundWorker](./) Fortschrittsaktualisierungen melden kann. |
| [ReportProgress](./reportprogress/)(int) | Löst das Ereignis [System::ComponentModel::BackgroundWorker::ProgressChanged](./progresschanged/) aus. |
| [ReportProgress](./reportprogress/)(int, const System::SharedPtr\<System::Object\>\&) | Löst das Ereignis [System::ComponentModel::BackgroundWorker::ProgressChanged](./progresschanged/) mit dem userState-Objekt aus. |
| [RunWorkerAsync](./runworkerasync/)() | Startet die Ausführung einer Hintergrundoperation. |
| [RunWorkerAsync](./runworkerasync/)(const System::SharedPtr\<System::Object\>\&) | Startet die Ausführung einer Hintergrundoperation. |
| [set_WorkerReportsProgress](./set_workerreportsprogress/)(bool) | Setzt einen Wert, der angibt, ob der [System::ComponentModel::BackgroundWorker](./) Fortschrittsaktualisierungen melden kann. |
| [~BackgroundWorker](./~backgroundworker/)() | Destruktor. |
## Felder

| Feld | Beschreibung |
| --- | --- |
| [DoWork](./dowork/) | Tritt ein, wenn [System::ComponentModel::BackgroundWorker::RunWorkerAsync](./runworkerasync/) aufgerufen wird. |
| [ProgressChanged](./progresschanged/) | Tritt ein, wenn [System::ComponentModel::BackgroundWorker::ReportProgress(int)](./reportprogress/) aufgerufen wird. |
| [RunWorkerCompleted](./runworkercompleted/) | Tritt ein, wenn die Hintergrundoperation abgeschlossen ist, abgebrochen wurde oder eine Ausnahme ausgelöst hat. |
## Siehe auch

* Class [Component](../component/)
* Namespace [System::ComponentModel](../)
* Library [Aspose.Font for C++](../../)
