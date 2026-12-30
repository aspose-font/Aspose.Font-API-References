---
title: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::connect metod"
linktitle: "anslut"
second_title: "Aspose.Font för C++"
description: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::connect metod. Lägger till den angivna delegaten i samlingen i C++."
type: docs
weight: 400
url: /sv/cpp/system/multicastdelegate_returntype(argumenttypes...)_/connect/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(Callback) method


Lägger till den angivna delegaten i samlingen.

```cpp
MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(Callback callback)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| återanrop | Callback | Delegaten att lägga till i samlingen |

### ReturnValue

En referens till sig själv

## Se även

* Typedef [Callback](../callback/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(MemberType ClassType::*, ClassType *) method


Lägger till den angivna icke-statiska metoden från det angivna objektet i delegatsamlingen.

```cpp
template<class MemberType,class ClassType> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(MemberType ClassType::*member, ClassType *obj)
```


| Parameter | Beskrivning |
| --- | --- |
| MemberType | Typen av den icke-statiska metoden som ska läggas till delegatkollektionen |
| ClassType | Typen av objektmetoden som ska läggas till delegaten |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| medlem | MemberType ClassType::* | En pekare till den icke-statiska metoden för det angivna objektet |
| obj | ClassType * | En pekare till en objektmedlemsmetod som ska läggas till delegatkollektionen |

### ReturnValue

En referens till sig själv

## Se även

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(MemberType ClassType::*, const SharedPtr\<ClassType\>\&) method


Lägger till den angivna icke-statiska metoden från det angivna objektet i delegatsamlingen.

```cpp
template<class MemberType,class ClassType> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(MemberType ClassType::*member, const SharedPtr<ClassType> &obj)
```


| Parameter | Beskrivning |
| --- | --- |
| MemberType | Typen av den icke-statiska metoden som ska läggas till delegatkollektionen |
| ClassType | Typen av objektmetoden som ska läggas till delegatkollektionen |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| medlem | MemberType ClassType::* | En pekare till den icke-statiska metoden för det angivna objektet |
| obj | const SharedPtr\<ClassType\>\& | En delad pekare till en objektmedlemsmetod som ska läggas till delegatkollektionen |

### ReturnValue

En referens till sig själv

## Se även

* Typedef [SharedPtr](../../sharedptr/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(MulticastDelegate\&) method


Lägger till det angivna MulticastDelegate-objektet i delegatsamlingen.

```cpp
MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(MulticastDelegate &other)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | MulticastDelegate\& | En instans av klassen MulticastDelegate för att lägga till i delegatkollektionen |

### ReturnValue

En referens till sig själv

## Se även

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(std::function\<R(Args...)>) method


Lägger till det angivna funktionsobjektet i delegatkollektionen. Funktionsobjektet konverteras till delegattype [Callback](../callback/) innan det läggs till i kollektionen.

```cpp
template<class R,class...> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(std::function<R(Args...)> f)
```


| Parameter | Beskrivning |
| --- | --- |
| R | Returtyp för funktionsobjektet som ska läggas till i samlingen |
| Args | Argumentlistan för funktionsobjektet som ska läggas till i samlingen |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| f | std::function\<R(Args...)> | Funktionsobjektet som ska läggas till i samlingen |

### ReturnValue

En referens till sig själv

## Se även

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::connect(T\&&) method


Lägger till delegaterna från det angivna temporära MulticastDelegate-objektet i delegatsamlingen. Tillåter att ansluta resultatet av en typkonvertering till händelsens delegattype, t.ex. connect(static_cast<Handler>(lambda)), vilket är vad C#-kod som 'event += ((a, b) => ...)' översätts till.

```cpp
template<class T,typename std::enable_if< std::is_same< T, MulticastDelegate >::value, int >::type> MulticastDelegate & System::MulticastDelegate<ReturnType(ArgumentTypes...)>::connect(T &&other)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Måste vara exakt MulticastDelegate (endast rvalue); begränsad så att andra anropbara fortfarande löser sig till [connect(Callback)](./) |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | T\&& | En temporär instans av klassen MulticastDelegate för att lägga till i delegatkollektionen |

### ReturnValue

En referens till sig själv

## Se även

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
