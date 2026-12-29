---
title: "System::ComponentModel::TypeDescriptor classe"
linktitle: "TypeDescriptor"
second_title: "Aspose.Font per C++"
description: "System::ComponentModel::TypeDescriptor classe. Classe fittizia per consentire al codice che utilizza TypeDescriptor di compilare dopo la traduzione. Gli oggetti di questa classe devono essere allocati solo usando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fallimenti di asserzione. Avvolgere sempre questa classe in un puntatore System::SmartPtr e utilizzare questo puntatore per passarla alle funzioni come argomento in C++."
type: docs
weight: 1500
url: /it/cpp/system.componentmodel/typedescriptor/
---
## TypeDescriptor class


Classe fittizia per consentire al codice che utilizza TypeDescriptor di compilare dopo la traduzione. Gli oggetti di questa classe devono essere allocate solo usando la funzione [System::MakeObject()](../../system/makeobject/) funzione. Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fallimenti di asserzione. Avvolgere sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizzare questo puntatore per passarla alle funzioni come argomento.

```cpp
class TypeDescriptor : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| static [GetConverter](./getconverter/)(const TypeInfo\&) | Informazioni RTTI. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::ComponentModel](../)
* Library [Aspose.Font for C++](../../)
