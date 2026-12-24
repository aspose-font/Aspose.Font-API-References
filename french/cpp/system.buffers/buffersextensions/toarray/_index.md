---
title: "Méthode System::Buffers::BuffersExtensions::ToArray"
linktitle: "ToArray"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Buffers::BuffersExtensions::ToArray. Copie les éléments de la ReadOnlySequence donnée dans un tableau nouvellement alloué en C++."
type: docs
weight: 200
url: /fr/cpp/system.buffers/buffersextensions/toarray/
---
## BuffersExtensions::ToArray method


Copie les éléments de la [ReadOnlySequence](../../readonlysequence/) donnée dans un tableau nouvellement alloué.

```cpp
template<typename T> static SharedPtr<Array<T>> System::Buffers::BuffersExtensions::ToArray(const ReadOnlySequence<T> &sequence)
```


| Paramètre | Description |
| --- | --- |
| T | Le type des éléments. |

| Paramètre | Type | Description |
| --- | --- | --- |
| séquence | const ReadOnlySequence\<T\>\& | La séquence dont les éléments sont copiés. |

### ReturnValue

Un nouveau tableau contenant une copie des éléments de la séquence.

## Voir aussi

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Array](../../../system/array/)
* Class [ReadOnlySequence](../../readonlysequence/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
