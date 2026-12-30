---
title: "Clase System::ComponentModel::BackgroundWorker"
linktitle: "BackgroundWorker"
second_title: "Aspose.Font para C++"
description: "Clase System::ComponentModel::BackgroundWorker. Los objetos de esta clase solo deben asignarse usando la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use este puntero para pasarlo a funciones como argumento en C++."
type: docs
weight: 200
url: /es/cpp/system.componentmodel/backgroundworker/
---
## BackgroundWorker class


Los objetos de esta clase solo deben asignarse usando la función [System::MakeObject()](../../system/makeobject/). Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use este puntero para pasarlo a funciones como argumento.

```cpp
class BackgroundWorker : public System::ComponentModel::Component
```

## Métodos

| Método | Descripción |
| --- | --- |
| [BackgroundWorker](./backgroundworker/)() | Información RTTI. |
| [get_WorkerReportsProgress](./get_workerreportsprogress/)() const | Obtiene un valor que indica si el [System::ComponentModel::BackgroundWorker](./) puede informar actualizaciones de progreso. |
| [ReportProgress](./reportprogress/)(int) | Genera el evento [System::ComponentModel::BackgroundWorker::ProgressChanged](./progresschanged/). |
| [ReportProgress](./reportprogress/)(int, const System::SharedPtr\<System::Object\>\&) | Genera el evento [System::ComponentModel::BackgroundWorker::ProgressChanged](./progresschanged/) con el objeto userState. |
| [RunWorkerAsync](./runworkerasync/)() | Inicia la ejecución de una operación en segundo plano. |
| [RunWorkerAsync](./runworkerasync/)(const System::SharedPtr\<System::Object\>\&) | Inicia la ejecución de una operación en segundo plano. |
| [set_WorkerReportsProgress](./set_workerreportsprogress/)(bool) | Establece un valor que indica si el [System::ComponentModel::BackgroundWorker](./) puede informar actualizaciones de progreso. |
| [~BackgroundWorker](./~backgroundworker/)() | Destructor. |
## Campos

| Campo | Descripción |
| --- | --- |
| [DoWork](./dowork/) | Ocurre cuando se llama a [System::ComponentModel::BackgroundWorker::RunWorkerAsync](./runworkerasync/). |
| [ProgressChanged](./progresschanged/) | Ocurre cuando se llama a [System::ComponentModel::BackgroundWorker::ReportProgress(int)](./reportprogress/). |
| [RunWorkerCompleted](./runworkercompleted/) | Ocurre cuando la operación en segundo plano ha finalizado, ha sido cancelada o ha generado una excepción. |
## Ver también

* Class [Component](../component/)
* Namespace [System::ComponentModel](../)
* Library [Aspose.Font for C++](../../)
