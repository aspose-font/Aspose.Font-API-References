---
title: "Classe System::Collections::Generic::IList"
linktitle: "IList"
second_title: "Aspose.Font per C++"
description: "Classe System::Collections::Generic::IList. Interfaccia di un contenitore indicizzato di elementi. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fallimenti di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e utilizza questo puntatore per passarlo alle funzioni come argomento in C++."
type: docs
weight: 2700
url: /it/cpp/system.collections.generic/ilist/
---
## IList class


Interfaccia di un contenitore indicizzato di elementi. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fallimenti di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizza questo puntatore per passarlo alle funzioni come argomento.

```cpp
template<typename T>class IList : public System::Collections::Generic::ICollection<T>
```


| Parametro | Descrizione |
| --- | --- |
| T | Tipo elemento. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [_add_range](./_add_range/)(std::initializer_list\<T\>) | Aggiunge un intervallo di elementi alla collezione. |
| [get_IsFixedSize](./get_isfixedsize/)() | Verifica se la collezione ha dimensione fissa. |
| virtual [idx_get](./idx_get/)(int) const | Restituisce l'elemento all'indice specificato. |
| virtual [idx_set](./idx_set/)(int, T) | Imposta l'elemento all'indice specificato. |
| virtual [IndexOf](./indexof/)(const T\&) const | Restituisce l'indice della prima occorrenza dell'elemento nel contenitore. |
| virtual [Insert](./insert/)(int, const T\&) | Inserisce un elemento nella posizione specificata, spostando gli altri elementi. |
| virtual [RemoveAt](./removeat/)(int) | Rimuove l'elemento all'indice specificato. |
## Typedefs

| Definizione di tipo | Descrizione |
| --- | --- |
| [BaseType](./basetype/) | Informazioni RTTI. |
| [ThisType](./thistype/) | Questo tipo. |
| [ValueType](./valuetype/) | Tipo valore. |

## Vedi anche

* Class [ICollection](../icollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
