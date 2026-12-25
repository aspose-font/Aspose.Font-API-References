---
title: "System::BoxedEnum classe"
linktitle: "BoxedEnum"
second_title: "Aspose.Font per C++"
description: "System::BoxedEnum classe. Rappresenta un valore di enumerazione boxed. Gli oggetti di questa classe devono essere allocati solo usando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e usa questo puntatore per passarlo alle funzioni come argomento in C++."
type: docs
weight: 900
url: /it/cpp/system/boxedenum/
---
## BoxedEnum class


Rappresenta un valore di enumerazione boxed. Gli oggetti di questa classe devono essere allocati solo usando la funzione [System::MakeObject()](../makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../smartptr/) e usa questo puntatore per passarlo alle funzioni come argomento.

```cpp
template<typename E,typename UT>class BoxedEnum : public System::BoxedValue<typename std::underlying_type<E>::type>
```


| Parametro | Descrizione |
| --- | --- |
| E | Tipo del valore di enumerazione |
| UT | Il tipo sottostante dell'enumerazione **E** |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [BoxedEnum](./boxedenum/)(E) | Costruisce un'istanza che rappresenta il valore di enumerazione specificato. |
| [GetUnsignedLongLongValue](./getunsignedlonglongvalue/)() const override | Converte il valore della costante di enumerazione boxed in un valore intero a 64 bit. |
| [IsBoxedEnum](./isboxedenum/)() override | Determina se l'oggetto corrente rappresenta un valore boxed di tipo enum. |
| [ToString](./tostring/)() const override | Converte il valore boxed rappresentato dall'oggetto corrente in una stringa. |

## Vedi anche

* Class [BoxedValue](../boxedvalue/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
