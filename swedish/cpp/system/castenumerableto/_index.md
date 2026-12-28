---
title: "System::CastEnumerableTo-metod"
linktitle: "CastEnumerableTo"
second_title: "Aspose.Font för C++"
description: "System::CastEnumerableTo-metod. Utför den explicita castningen av element i det angivna enumerabla objektet till en annan typ i C++."
type: docs
weight: 16900
url: /sv/cpp/system/castenumerableto/
---
## System::CastEnumerableTo(const From\&) method


Utför den explicita castningen av element i det angivna enumerabla objektet till en annan typ.

```cpp
template<class To,class From> std::enable_if<System::detail::has_method_get_Count<From>::value, Collections::Generic::ListPtr<To>>::type System::CastEnumerableTo(const From &enumerable)
```


| Parameter | Beskrivning |
| --- | --- |
| Till | Typen att statiskt casta elementen i det enumerabla objektet till |
| From | Typen av enumerabelt objekt |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| enumerabel | const From\& | är en arvtagare till ett Enumerable-objekt med definierad get_Count-metod och innehåller elementen som ska castas |

### ReturnValue

En pekare till en ny samling som innehåller element av typen **To** motsvarande elementen i **enumerable**

## Se även

* Class [ListPtr](../../system.collections.generic/listptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::CastEnumerableTo(const From\&) method


Utför den explicita castningen av element i det angivna enumerabla objektet till en annan typ.

```cpp
template<class To,class From> std::enable_if<!System::detail::has_method_get_Count<From>::value, Collections::Generic::ListPtr<To>>::type System::CastEnumerableTo(const From &enumerable)
```


| Parameter | Beskrivning |
| --- | --- |
| Till | Typen att statiskt casta elementen i det enumerabla objektet till |
| From | Typen av enumerabelt objekt |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| enumerabel | const From\& | Enumerable-objekt som innehåller elementen som ska castas |

### ReturnValue

En pekare till en ny samling som innehåller element av typen **To** motsvarande elementen i **enumerable**

## Se även

* Class [ListPtr](../../system.collections.generic/listptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
