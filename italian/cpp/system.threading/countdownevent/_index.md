---
title: "System::Threading::CountdownEvent class"
linktitle: "CountdownEvent"
second_title: "Aspose.Font per C++"
description: "System::Threading::CountdownEvent class. Blocca i thread in attesa finché il conteggio non raggiunge zero. Gli oggetti di questa classe dovrebbero essere allocati solo usando System::MakeObject() in C++."
type: docs
weight: 600
url: /it/cpp/system.threading/countdownevent/
---
## CountdownEvent class


Blocca i thread in attesa finché il conteggio non raggiunge zero. Gli oggetti di questa classe dovrebbero essere allocati solo usando [System::MakeObject()](../../system/makeobject/).

```cpp
class CountdownEvent : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [AddCount](./addcount/)() | Incrementa il conteggio; non consentito quando il conteggio è zero. |
| explicit [CountdownEvent](./countdownevent/)(int) |  |
| [get_CurrentCount](./get_currentcount/)() const | Conteggio corrente. |
| [get_InitialCount](./get_initialcount/)() const | Conteggio iniziale fornito al momento della costruzione. |
| [get_IsSet](./get_isset/)() const | Vero se il conteggio è zero. |
| [Reset](./reset/)() | Reimposta il conteggio a initialCount. Non consentito mentre esistono thread in attesa. |
| [Signal](./signal/)() | Decrementa il conteggio; imposta l'evento interno quando raggiunge 0. Lancia System::InvalidOperationException se è già zero. |
| [SignalAndCheck](./signalandcheck/)() | Segnala e, se il conteggio diventa zero, restituisce true. |
| [Wait](./wait/)(int) | Blocca finché il conteggio non raggiunge zero o il timeout scade. |
| [Wait](./wait/)() | Blocca indefinitamente finché il conteggio non raggiunge zero. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
