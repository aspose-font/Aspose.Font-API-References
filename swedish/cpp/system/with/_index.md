---
title: "System::With-metod"
linktitle: "With"
second_title: "Aspose.Font för C++"
description: "System::With-metod. Klonar referenspost och tillämpar initieringsfunktor på den i C++."
type: docs
weight: 42200
url: /sv/cpp/system/with/
---
## System::With(const SharedPtr\<T\>\&, const A\&) method


Klonar referenspost och tillämpar initieringsfunktor på den.

```cpp
template<typename T,typename A> SharedPtr<T> System::With(const SharedPtr<T> &record, const A &initializer)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Posttyp att klona. |
| A | Typ av initieringsfunktor. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| post | const SharedPtr\<T\>\& | Delad pekare till objektet som ska klonas och initieras. |
| initierare | const A\& | Initieringsfunktor som tillämpas på postklonen. |

### ReturnValue

Delad pekare till den klonade posten.

## Se även

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::With(const T\&, const A\&) method


Kopierar strukturell post och tillämpar initieringsfunktor på den.

```cpp
template<typename T,typename A> T System::With(const T &record, const A &initializer)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Posttyp att kopiera. |
| A | Typ av initieringsfunktor. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| post | const T\& | Post att kopiera och initiera. |
| initierare | const A\& | Initieringsfunktor som tillämpas på postkopian. |

### ReturnValue

Kopierad post.

## Se även

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
