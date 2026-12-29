---
title: "System::Buffers::IBufferWriter classe"
linktitle: "IBufferWriter"
second_title: "Aspose.Font per C++"
description: "System::Buffers::IBufferWriter classe. Rappresenta un sink per i dati, nel quale un consumatore può scrivere dati. Gli oggetti di questa classe devono essere allocati solo usando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e utilizza questo puntatore per passarlo alle funzioni come argomento in C++."
type: docs
weight: 400
url: /it/cpp/system.buffers/ibufferwriter/
---
## IBufferWriter class


Rappresenta un sink per i dati, nel quale un consumatore può scrivere dati. Gli oggetti di questa classe devono essere allocati solo usando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizza questo puntatore per passarlo alle funzioni come argomento.

```cpp
template<typename T>class IBufferWriter : public virtual System::Object
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo dell'elemento contenuto dallo scrittore. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [Advance](./advance/)(int32_t) | Notifica l'implementazione di [IBufferWriter](./) che **count** elementi sono stati scritti in output. |
| virtual [GetMemory](./getmemory/)(int32_t) | Restituisce un oggetto [Memory](../../system/memory/) su cui è possibile scrivere, garantito contenere almeno **sizeHint** elementi. |
| virtual [GetSpan](./getspan/)(int32_t) | Restituisce uno [Span](../../system/span/) su cui è possibile scrivere, garantito contenere almeno **sizeHint** elementi. |

## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
