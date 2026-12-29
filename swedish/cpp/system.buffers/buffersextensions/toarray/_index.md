---
title: "System::Buffers::BuffersExtensions::ToArray metod"
linktitle: "ToArray"
second_title: "Aspose.Font för C++"
description: "System::Buffers::BuffersExtensions::ToArray metod. Kopierar elementen i den angivna ReadOnlySequence till en nyallokerad array i C++."
type: docs
weight: 200
url: /sv/cpp/system.buffers/buffersextensions/toarray/
---
## BuffersExtensions::ToArray method


Kopierar elementen i den angivna [ReadOnlySequence](../../readonlysequence/) till en nyallokerad array.

```cpp
template<typename T> static SharedPtr<Array<T>> System::Buffers::BuffersExtensions::ToArray(const ReadOnlySequence<T> &sequence)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av element. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sekvens | const ReadOnlySequence\<T\>\& | Sekvensen vars element kopieras. |

### ReturnValue

En ny array som innehåller en kopia av elementen i sekvensen.

## Se även

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [Array](../../../system/array/)
* Class [ReadOnlySequence](../../readonlysequence/)
* Class [BuffersExtensions](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
