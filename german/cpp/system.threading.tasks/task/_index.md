---
title: "System::Threading::Tasks::Task-Klasse"
linktitle: "Task"
second_title: "Aspose.Font für C++"
description: "System::Threading::Tasks::Task-Klasse. Stellt eine asynchrone Operation dar, die abgewartet und mit anderen Aufgaben in C++ kombiniert werden kann."
type: docs
weight: 600
url: /de/cpp/system.threading.tasks/task/
---
## Task class


Stellt eine asynchrone Operation dar, die abgewartet und mit anderen Aufgaben kombiniert werden kann.

```cpp
class Task : public System::IDisposable
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [Activate](./activate/)(const SharedPtr\<TaskScheduler\>\&) | Aktiviert die Aufgabe zur Ausführung auf einem Scheduler. |
| [AddCompletionAction](./addcompletionaction/)(const Action<>\&) | Fügt eine Fortsetzungsaktion hinzu, die nach Abschluss ausgeführt wird. |
| [Cancel](./cancel/)() | Markiert die Aufgabe als abgebrochen und beendet die Aufgabe. |
| [Complete](./complete/)() | Markiert die Aufgabe als abgeschlossen und beendet die Aufgabe. |
| [ConfigureAwait](./configureawait/)(bool) const | Konfiguriert, wie Await‑Aufrufe auf dieser Aufgabe sich hinsichtlich der Kontextübernahme verhalten sollen. |
| [ContinueWith](./continuewith/)(const Action\<TaskPtr\>\&) | Erstellt eine Fortsetzung, die ausgeführt wird, wenn der Task abgeschlossen ist. |
| [ContinueWith](./continuewith/)(const Func\<TaskPtr, TResult\>\&) | Erstellt eine Fortsetzung, die ausgeführt wird, wenn der Task abgeschlossen ist. |
| [Deactivate](./deactivate/)() | Deaktiviert die Aufgabe für die Ausführung auf ihrem aktuellen Scheduler, falls vorhanden. |
| [Dispose](./dispose/)() override | Gibt die mit der Aufgabe verbundenen Ressourcen frei. |
| [Execute](./execute/)() | Führt die Funktion der Aufgabe aus. |
| [get_AsyncState](./get_asyncstate/)() const | Ruft das benutzerdefinierte Zustandsobjekt ab, das mit der Aufgabe verknüpft ist. |
| static [get_CompletedTask](./get_completedtask/)() | Ruft eine abgeschlossene Aufgabe (Singleton) ab. |
| static [get_CurrentId](./get_currentid/)() |  |
| [get_Exception](./get_exception/)() const | Ruft die ID für die Aufgabe ab. |
| [get_Id](./get_id/)() const |  |
| [get_IsCanceled](./get_iscanceled/)() const | Ermittelt, ob die Aufgabe aufgrund einer Abbruchanforderung beendet wurde. |
| [get_IsCompleted](./get_iscompleted/)() const | Ermittelt, ob die Aufgabe abgeschlossen ist. |
| [get_IsFaulted](./get_isfaulted/)() const | Ermittelt, ob die Aufgabe aufgrund einer nicht behandelten Ausnahme beendet wurde. |
| [get_Scheduler](./get_scheduler/)() const | Ruft den Scheduler ab, der mit dieser Aufgabe verknüpft ist. |
| [get_Status](./get_status/)() const | Ruft den aktuellen Status der Aufgabe ab. |
| [GetAwaiter](./getawaiter/)() const | Ruft einen Awaiter für diese Aufgabe ab, der mit Await verwendet werden kann. |
| [RunSynchronously](./runsynchronously/)() | Führt die Aufgabe synchron im aktuellen Thread aus. |
| [RunSynchronously](./runsynchronously/)(const SharedPtr\<TaskScheduler\>\&) | Führt die Aufgabe synchron mit dem angegebenen Scheduler aus. |
| [set_Function](./set_function/)(const FunctionT\&) | Legt die auszuführende interne Funktion fest. |
| [set_Scheduler](./set_scheduler/)(const SharedPtr\<TaskScheduler\>\&) | Legt den Scheduler fest, der mit dieser Aufgabe verknüpft ist. |
| [set_Status](./set_status/)(TaskStatus) | Legt den Aufgabenstatus fest. |
| [Start](./start/)() | Startet die Aufgabenausführung mit dem Standardscheduler. |
| [Start](./start/)(const SharedPtr\<TaskScheduler\>\&) | Startet die Aufgabenausführung mit dem angegebenen Scheduler. |
| [Task](./task/)(const Action<>\&) | Konstruiert ein [Task](./) mit einer auszuführenden Aktion. |
| [Task](./task/)(const Action<>\&, const CancellationToken\&) | Konstruiert ein [Task](./) mit einer Aktion und einem Abbruch-Token. |
| [Task](./task/)(const Action\<SharedPtr\<Object\>\>\&, const SharedPtr\<Object\>\&) | Konstruiert ein [Task](./) mit einer zustandsbehafteten Aktion und einem Zustandsobjekt. |
| [Task](./task/)(const Action\<SharedPtr\<Object\>\>\&, const SharedPtr\<Object\>\&, const CancellationToken\&) | Konstruiert ein [Task](./) mit einer zustandsbehafteten Aktion, Zustand und Abbruch-Token. |
| [Task](./task/)() | Interner Konstruktor zum Erstellen nicht initialisierter Aufgaben. |
| [Wait](./wait/)(const CancellationToken\&) | Wartet darauf, dass die Aufgabe mit Unterstützung für Abbruch beendet wird. |
| [Wait](./wait/)() | Wartet darauf, dass die Aufgabe beendet wird. |
| [~Task](./~task/)() | Destruktor. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [FunctionT](./functiont/) | Interne Implementierung. Nicht für Benutzercode. |
## Hinweise


Stellt eine C++-Implementierung bereit, die der [System.Threading.Tasks.Task](./)-Klasse in .NET ähnelt und Abbruch, Fortsetzungen sowie async/await‑Muster unterstützt.
## Siehe auch

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Threading::Tasks](../)
* Library [Aspose.Font for C++](../../)
