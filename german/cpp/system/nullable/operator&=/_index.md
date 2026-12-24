---
title: "System::Nullable::operator&= Methode"
linktitle: "operator&="
second_title: "Aspose.Font für C++"
description: "System::Nullable::operator&= Methode. Wendet operator&=() auf den vom aktuellen Objekt dargestellten Wert an, wobei der angegebene Wert als Rechtsargument in C++ verwendet wird."
type: docs
weight: 1100
url: /de/cpp/system/nullable/operator&=/
---
## Nullable::operator&= method


Wendet [operator&=()](./) auf den vom aktuellen Objekt dargestellten Wert an, wobei der angegebene Wert als Rechtsargument verwendet wird.

```cpp
template<typename T1> std::enable_if<std::is_same<T1, bool>::value, Nullable<T>>::type System::Nullable<T>::operator&=(bool other)
```


| Parameter | Beschreibung |
| --- | --- |
| T1 | Der Template-Parameter, um SFINAE zu aktivieren. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| other | bool | Ein boolescher Wert, der als Rechtswert des [operator&=()](./) verwendet wird, das auf den vom aktuellen Objekt dargestellten Wert angewendet wird. |

### ReturnValue

Eine Referenz auf das Objekt selbst.

## Siehe auch

* Class [Nullable](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
