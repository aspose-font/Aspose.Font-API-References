---
title: "System::ComponentModel::RunWorkerCompletedEventArgs classe"
linktitle: "RunWorkerCompletedEventArgs"
second_title: "Aspose.Font per C++"
description: "System::ComponentModel::RunWorkerCompletedEventArgs classe. Un'istanza di questa classe viene passata come argomento al delegato RunWorkerCompletedEventHandler. Gli oggetti di questa classe devono essere allocati solo usando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fallimenti di asserzione. Avvolgere sempre questa classe in un puntatore System::SmartPtr e utilizzare questo puntatore per passarla alle funzioni come argomento in C++."
type: docs
weight: 1300
url: /it/cpp/system.componentmodel/runworkercompletedeventargs/
---
## RunWorkerCompletedEventArgs class


Un'istanza di questa classe viene passata come argomento al delegato RunWorkerCompletedEventHandler. Gli oggetti di questa classe devono essere allocate solo usando la funzione [System::MakeObject()](../../system/makeobject/) funzione. Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fallimenti di asserzione. Avvolgere sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizzare questo puntatore per passarla alle funzioni come argomento.

```cpp
class RunWorkerCompletedEventArgs : public System::ComponentModel::AsyncCompletedEventArgs
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_Result](./get_result/)() const | Ottiene un valore che rappresenta il risultato di un'operazione asincrona. |
| [RunWorkerCompletedEventArgs](./runworkercompletedeventargs/)(const System::SharedPtr\<System::Object\>\&, const System::Exception\&, bool) | Informazioni RTTI. |
## Campi

| Campo | Descrizione |
| --- | --- |
| static [Empty](../../system/eventargs/empty/) | Un membro statico che rappresenta un puntatore condiviso "vuoto" [EventArgs](../../system/eventargs/) (null-pointer). |
## Vedi anche

* Class [AsyncCompletedEventArgs](../asynccompletedeventargs/)
* Namespace [System::ComponentModel](../)
* Library [Aspose.Font for C++](../../)
