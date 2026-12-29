---
title: "classe System::Collections::Generic::IReadOnlyDictionary"
linktitle: "IReadOnlyDictionary"
second_title: "Aspose.Font per C++"
description: "classe System::Collections::Generic::IReadOnlyDictionary. Interfaccia per contenitori simili a dizionari in sola lettura. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fallimenti di asserzione. Avvolgere sempre questa classe in un puntatore System::SmartPtr e utilizzare questo puntatore per passarlo alle funzioni come argomento in C++."
type: docs
weight: 2900
url: /it/cpp/system.collections.generic/ireadonlydictionary/
---
## IReadOnlyDictionary class


Interfaccia per contenitori simili a dizionari in sola lettura. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fallimenti di asserzione. Avvolgere sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizzare questo puntatore per passarlo alle funzioni come argomento.

```cpp
template<typename TKey,typename TValue>class IReadOnlyDictionary : public System::Collections::Generic::IReadOnlyCollection<KeyValuePair<TKey, TValue>>
```


| Parametro | Descrizione |
| --- | --- |
| TKey | Tipo di chiave. |
| TValue | Tipo valore. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [ContainsKey](./containskey/)(const TKey\&) const | Informazioni RTTI. |
| virtual [idx_get](./idx_get/)(const TKey\&) const | Funzione getter. |
| virtual [TryGetValue](./trygetvalue/)(const TKey\&, TValue\&) const | Cerca il valore e lo recupera se trovato. |

## Vedi anche

* Class [IReadOnlyCollection](../ireadonlycollection/)
* Namespace [System::Collections::Generic](../)
* Library [Aspose.Font for C++](../../)
