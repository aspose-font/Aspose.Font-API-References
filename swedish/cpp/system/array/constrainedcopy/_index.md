---
title: "System::Array::ConstrainedCopy method"
linktitle: "ConstrainedCopy"
second_title: "Aspose.Font för C++"
description: "System::Array::ConstrainedCopy‑metoden. Kopierar ett intervall av element från en System.Array som börjar vid den angivna källan i C++."
type: docs
weight: 4900
url: /sv/cpp/system/array/constrainedcopy/
---
## Array::ConstrainedCopy method


Kopierar ett intervall av element från en [System.Array](../) som börjar vid den angivna källan.

```cpp
template<typename SrcType,typename DstType> static void System::Array<T>::ConstrainedCopy(const ArrayPtr<SrcType> &srcArray, int64_t srcIndex, const ArrayPtr<DstType> &dstArray, int64_t dstIndex, int64_t count)
```


| Parameter | Beskrivning |
| --- | --- |
| SrcType | Typ av element i källarray |
| DstType | Typ av element i destinationsarray |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| srcArray | const ArrayPtr\<SrcType\>\& | Källarray |
| srcIndex | int64_t | [Index](../../index/) i källarrayen som anger början av intervallet av objekt att kopiera |
| dstArray | const ArrayPtr\<DstType\>\& | Destinationsarray |
| dstIndex | int64_t | [Index](../../index/) i destinationsarrayen för att börja infoga kopierade objekt |
| count | int64_t | Antalet element att kopiera |
## Anmärkningar


TILLFÄLLIG RÅ IMPLEMENTERING UTAN NÅGRA OFÄRDIGA!
## Se även

* Typedef [ArrayPtr](../../arrayptr/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
