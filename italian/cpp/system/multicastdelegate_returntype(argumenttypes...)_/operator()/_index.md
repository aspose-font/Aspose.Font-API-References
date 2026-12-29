---
title: "Metodo System::MulticastDelegate< ReturnType(ArgumentTypes...)>::operator()"
linktitle: "operator()"
second_title: "Aspose.Font per C++"
description: "Metodo System::MulticastDelegate< ReturnType(ArgumentTypes...)>::operator(). Invoca tutti i delegati attualmente presenti nella collezione di delegati. I delegati vengono invocati nello stesso ordine in cui sono stati aggiunti alla collezione. L'operatore blocca l'esecuzione finché i delegati non sono eseguiti in C++."
type: docs
weight: 1500
url: /it/cpp/system/multicastdelegate_returntype(argumenttypes...)_/operator()/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::operator() method


Invoca tutti i delegati attualmente presenti nella raccolta di delegati. I delegati sono invocati nello stesso ordine in cui sono stati aggiunti alla raccolta. L'operatore blocca l'esecuzione finché i delegati non sono eseguiti.

```cpp
ReturnType System::MulticastDelegate<ReturnType(ArgumentTypes...)>::operator()(ArgumentTypes... args) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| args | ArgumentTypes... | Argomenti da passare ai delegati da invocare |

### ReturnValue

Valore di ritorno dell'ultimo delegato invocato

## Vedi anche

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
