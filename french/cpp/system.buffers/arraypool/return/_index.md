---
title: "Méthode System::Buffers::ArrayPool::Return"
linktitle: "Retour"
second_title: "Aspose.Font pour C++"
description: "Méthode System::Buffers::ArrayPool::Return. Retourne un tampon précédemment loué au pool en C++."
type: docs
weight: 300
url: /fr/cpp/system.buffers/arraypool/return/
---
## ArrayPool::Return method


Retourne un tampon précédemment loué au pool.

```cpp
void System::Buffers::ArrayPool<T>::Return(const ArrayPtr<T> &array, bool clearArray=false)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| array | const ArrayPtr\<T\>\& | Le tampon obtenu précédemment à partir de [Rent()](../rent/). |
| clearArray | bool | Si vrai, le contenu du tampon est effacé avant d'être mis en pool. |
## Remarques



Les tableaux dont la longueur ne correspond pas à la configuration de ce pool (par exemple ceux qui ont été alloués par [Rent()](../rent/) au-delà de m_maxArrayLength, ou provenant d'un autre pool) ne sont pas mis en pool et sont simplement libérés par le mécanisme de comptage de références / [GC](../../../system/gc/).

## Voir aussi

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
