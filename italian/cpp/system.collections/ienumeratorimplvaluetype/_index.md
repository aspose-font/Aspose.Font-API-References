---
title: "System::Collections::IEnumeratorImplValueType class"
linktitle: "IEnumeratorImplValueType"
second_title: "Aspose.Font per C++"
description: "classe System::Collections::IEnumeratorImplValueType. Wrapper che crea un'implementazione non generica di IEnumerator sopra l'iteratore generico IEnumeratorImplRefType - wrapper per i tipi valore in C++."
type: docs
weight: 900
url: /it/cpp/system.collections/ienumeratorimplvaluetype/
---
## IEnumeratorImplValueType class


Wrapper che crea un'implementazione non generica di [IEnumerator](../ienumerator/) sopra l'iteratore generico [IEnumeratorImplRefType](../ienumeratorimplreftype/) - wrapper per i tipi valore.

```cpp
template<typename T>class IEnumeratorImplValueType : public System::Collections::IEnumerator
```


| Parametro | Descrizione |
| --- | --- |
| T | Tipo elemento. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_Current](./get_current/)() const override | Ottiene l'elemento corrente. |
| [IEnumeratorImplValueType](./ienumeratorimplvaluetype/)(System::SharedPtr\<System::Collections::Generic::IEnumerator\<T\>\>) | costruttore del wrapper |
| [MoveNext](./movenext/)() override | Sposta l'enumeratore al prossimo elemento. Se non è stato referenziato alcun elemento prima, imposta il riferimento al primo elemento disponibile. Se si raggiunge la fine del contenitore, non fa nulla. |

## Vedi anche

* Class [IEnumerator](../ienumerator/)
* Namespace [System::Collections](../)
* Library [Aspose.Font for C++](../../)
