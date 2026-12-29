---
title: "System::Buffers::BuffersExtensions::ToArray metodo"
linktitle: "ToArray"
second_title: "Aspose.Font per C++"
description: "System::Buffers::BuffersExtensions::ToArray metodo. Copia gli elementi della ReadOnlySequence fornita in un nuovo array allocato in C++."
type: docs
weight: 200
url: /it/cpp/system.buffers/buffersextensions/toarray/
---
## BuffersExtensions::ToArray method


Copia gli elementi della [ReadOnlySequence](../../readonlysequence/) fornita in un nuovo array allocato.

```cpp
template<typename T> static SharedPtr<Array<T>> System::Buffers::BuffersExtensions::ToArray(const ReadOnlySequence<T> &sequence)
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo degli elementi. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| sequenza | const ReadOnlySequence\<T\>\& | La sequenza i cui elementi sono copiati. |

### ReturnValue

Un nuovo array contenente una copia degli elementi nella sequenza.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Array](../../../system/array/)
* Class [ReadOnlySequence](../../readonlysequence/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
