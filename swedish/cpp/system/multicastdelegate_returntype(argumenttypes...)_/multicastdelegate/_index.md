---
title: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate‑metod"
linktitle: "MulticastDelegate"
second_title: "Aspose.Font för C++"
description: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate‑metod. Skapar en tom kollektion i C++."
type: docs
weight: 100
url: /sv/cpp/system/multicastdelegate_returntype(argumenttypes...)_/multicastdelegate/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate() method


Skapar en tom samling.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate()
```

## Se även

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback\&&) method


Skapar en instans och lägger den angivna delegaten i delegatsamlingen.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback &&initial)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| initial | Callback\&& | En delegat att lägga till i delegatkollektionen |

## Se även

* Typedef [Callback](../callback/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate\&) method


Utför en ytlig kopiering av delegatsamlingen.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate &o)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| o | const MulticastDelegate\& | En instans av MulticastDelegate‑klassen för att kopiera delegatkollektionen från. |

## Se även

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(F\&&) method


Skapar en instans och lägger den angivna anropbara i delegatsamlingen. Accepterar lambdas, funktorer och alla anropbara som kan konverteras till std::function<ReturnType(ArgumentTypes...)>.

```cpp
template<class F,typename std::enable_if< !std::is_same< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_convertible< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_same< typename std::decay< F >::type, std::nullptr_t >::value &&std::is_convertible< decltype(std::declval< typename std::decay< F >::type & >()(std::declval< ArgumentTypes >()...)), ReturnType >::value,int,::type> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(F &&arg)
```


| Parameter | Beskrivning |
| --- | --- |
| F | Typen av den anropbara; den måste kunna anropas med delegatens argumentlista och returnera ett värde som kan konverteras till delegatens returtyp. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg | F\&& | Ett anropbart objekt att lägga till delegatkollektionen |

## Se även

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate\&&) method


Flyttkonstruktor.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate &&o) noexcept
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| o | MulticastDelegate\&& | En instans av MulticastDelegate-klassen att flytta delegatsamlingen från. |

## Se även

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function\<ReturnType(ArgumentTypes...)>) method


Skapar en instans och lägger det angivna värdet i delegatsamlingen.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function<ReturnType(ArgumentTypes...)> arg)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg | std::function\<ReturnType(ArgumentTypes...)> | Ett värde att lägga till delegatkollektionen |

## Se även

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t) method


Motsvarar standardkonstruktorn.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t)
```

## Se även

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(T) method


Skapar en instans och lägger det angivna värdet i delegatsamlingen.

```cpp
template<class T,typename> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(T arg)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typ av värdet som ska läggas till delegatkollektionen för den nykonstruerade instansen; typen måste kunna konverteras till [Callback](../callback/) typ. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg | T | Ett värde att lägga till delegatkollektionen |

## Se även

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
