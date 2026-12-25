---
title: "classe System::Threading::ManualResetEventSlim"
linktitle: "ManualResetEventSlim"
second_title: "Aspose.Font per C++"
description: "classe System::Threading::ManualResetEventSlim. Un evento manual-reset leggero che effettua una breve rotazione prima di ricorrere all'attesa del kernel. Gli oggetti di questa classe devono essere allocati solo usando System::MakeObject(). Non creare mai istanze sullo stack o tramite l'operatore new in C++."
type: docs
weight: 1000
url: /it/cpp/system.threading/manualreseteventslim/
---
## ManualResetEventSlim class


Un evento manual-reset leggero che effettua una breve rotazione prima di ricorrere all'attesa del kernel. Gli oggetti di questa classe devono essere allocati solo usando [System::MakeObject()](../../system/makeobject/). Non creare mai istanze sullo stack o tramite l'operatore new.

```cpp
class ManualResetEventSlim : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_IsSet](./get_isset/)() const | Vero se attualmente segnalato. |
| [get_SpinCount](./get_spincount/)() const | Conteggio di spin usato prima di ricorrere all'attesa del kernel. |
| [ManualResetEventSlim](./manualreseteventslim/)() | Costruttore predefinito: inizialmente non segnalato, conteggio di spin predefinito. |
| explicit [ManualResetEventSlim](./manualreseteventslim/)(bool) |  |
| [ManualResetEventSlim](./manualreseteventslim/)(bool, int) |  |
| [Reset](./reset/)() | Reimposta lo stato a non segnalato. |
| [Set](./set/)() | Imposta lo stato a segnalato e rilascia tutti gli attendenti. |
| [Wait](./wait/)(int) | Blocca fino a quando non è segnalato o il timeout scade. |
| [Wait](./wait/)() | Blocca indefinitamente fino a quando non è segnalato. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
