---
title: "System::Collections::Generic::IReadOnlyList class"
linktitle: "IReadOnlyList"
second_title: "Aspose.Font per C++"
description: "System::Collections::Generic::IReadOnlyList class. Interfaccia di un contenitore indicizzato di sola lettura di elementi. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgere sempre questa classe in un puntatore System::SmartPtr e utilizzare tale puntatore per passarlo alle funzioni come argomento in C++."
type: docs
weight: 3000
url: /it/cpp/system.collections.generic/ireadonlylist/
---
## IReadOnlyList class


Interfaccia di un contenitore indicizzato di sola lettura di elementi. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgere sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizzare tale puntatore per passarlo alle funzioni come argomento.

```cpp
template<typename T>class IReadOnlyList : public System::Collections::Generic::IReadOnlyCollection<T>
```


| Parametro | Descrizione |
| --- | --- |
| T | Tipo elemento. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [idx_get](./idx_get/)(int32_t) const | Restituisce l'elemento all'indice specificato. |
## Typedefs

| Definizione di tipo | Descrizione |
| --- | --- |
| [BaseType](./basetype/) | Informazioni RTTI. |
| [ThisType](./thistype/) | Questo tipo. |
| [ValueType](./valuetype/) | Tipo valore. |

## Vedi anche

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
