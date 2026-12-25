---
title: "System::Collections::Generic::IReadOnlyCollection classe"
linktitle: "IReadOnlyCollection"
second_title: "Aspose.Font per C++"
description: "System::Collections::Generic::IReadOnlyCollection class. Interfaccia di una collezione di soli lettura di elementi. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e usa questo puntatore per passarla alle funzioni come argomento in C++."
type: docs
weight: 2800
url: /it/cpp/system.collections.generic/ireadonlycollection/
---
## IReadOnlyCollection class


Interfaccia di una collezione di soli lettura di elementi. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e usa questo puntatore per passarla alle funzioni come argomento.

```cpp
template<typename T>class IReadOnlyCollection : public virtual System::Collections::Generic::IEnumerable<T>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [get_Count](./get_count/)() const | Ottiene il numero di elementi nella collezione. |
## Typedefs

| Definizione di tipo | Descrizione |
| --- | --- |
| [ThisType](./thistype/) | Nome del tipo di collezione. |
| [ValueType](./valuetype/) | Informazioni RTTI. |

## Vedi anche

* Class [IEnumerable](../ienumerable/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
