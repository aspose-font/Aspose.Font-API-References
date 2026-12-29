---
title: "System::Collections::Generic::DefaultComparer classe"
linktitle: "DefaultComparer"
second_title: "Aspose.Font per C++"
description: "System::Collections::Generic::DefaultComparer classe. Classe comparatore predefinita. Utilizza l'operatore < e l'operatore == per confrontare i valori. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgere sempre questa classe in un puntatore System::SmartPtr e utilizzare tale puntatore per passarlo alle funzioni come argomento in C++."
type: docs
weight: 1000
url: /it/cpp/system.collections.generic/defaultcomparer/
---
## DefaultComparer class


Classe comparatore predefinita. Utilizza l'operatore < e l'operatore == per confrontare i valori. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgere sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizzare tale puntatore per passarlo alle funzioni come argomento.

```cpp
template<class T,typename>class DefaultComparer : public System::Collections::Generic::IComparer<T>
```


| Parametro | Descrizione |
| --- | --- |
| T | Tipo da confrontare. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Compare](./compare/)(typename ThisType::args_type, typename ThisType::args_type) const override | Informazioni RTTI. |
## Typedefs

| Definizione di tipo | Descrizione |
| --- | --- |
| [BaseType](./basetype/) | Interfaccia implementata. |
| [ThisType](./thistype/) | Tipo corrente. |

## Vedi anche

* Class [IComparer](../icomparer/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
