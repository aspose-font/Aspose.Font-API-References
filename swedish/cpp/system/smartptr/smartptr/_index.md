---
title: "System::SmartPtr::SmartPtr konstruktor"
linktitle: "SmartPtr"
second_title: "Aspose.Font för C++"
description: "System::SmartPtr::SmartPtr konstruktor. Skapar en SmartPtr som delar äganderättsinformation med det ursprungliga värdet av ptr, men innehåller en orelaterad och ohanterad pekare p i C++."
type: docs
weight: 100
url: /sv/cpp/system/smartptr/smartptr/
---
## SmartPtr::SmartPtr(const SmartPtr\<P\>\&, Pointee_ *, SmartPtrMode) constructor


Skapar en [SmartPtr](../) som delar äganderättsinformation med det ursprungliga värdet av ptr, men innehåller en orelaterad och ohanterad pekare p.

```cpp
template<typename P> System::SmartPtr<T>::SmartPtr(const SmartPtr<P> &ptr, Pointee_ *p, SmartPtrMode mode=SmartPtrMode::Shared)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| ptr | const SmartPtr\<P\>\& | En annan smart pekare för att dela äganderätten från. |
| p | Pointee_ * | Pekare till ett objekt att hantera. |
| läge | SmartPtrMode | Pekarläge. |

## Se även

* Typedef [Pointee_](../pointee_/)
* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(const SmartPtr\<Q\>\&, SmartPtrMode) constructor


Kopierar och konstruerar ett [SmartPtr](../)-objekt. Båda pekarna pekar på samma objekt efteråt. Utför typkonvertering om det är tillåtet.

```cpp
template<class Q,typename> System::SmartPtr<T>::SmartPtr(const SmartPtr<Q> &x, SmartPtrMode mode=SmartPtrMode::Shared)
```


| Parameter | Beskrivning |
| --- | --- |
| Q | Typ av objekt som pekas på av x. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| x | const SmartPtr\<Q\>\& | Pekare att kopiera. |
| läge | SmartPtrMode | Pekarläge. |

## Se även

* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(const SmartPtr_\&, SmartPtrMode) constructor


Kopierar och konstruerar ett [SmartPtr](../)-objekt. Båda pekarna pekar på samma objekt efteråt.

```cpp
System::SmartPtr<T>::SmartPtr(const SmartPtr_ &ptr, SmartPtrMode mode=SmartPtrMode::Shared)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| ptr | const SmartPtr_\& | Pekare att kopiera. |
| läge | SmartPtrMode | Pekarläge. |

## Se även

* Typedef [SmartPtr_](../smartptr_/)
* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(const Y\&) constructor


Initierar tom array. Används för att översätta vissa C#-kodkonstruktioner.

```cpp
template<typename Y,typename> System::SmartPtr<T>::SmartPtr(const Y &)
```


| Parameter | Beskrivning |
| --- | --- |
| Y | Platshållare för typen EmptyArrayInitializer. |

## Se även

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(Pointee_ *, SmartPtrMode) constructor


Skapar en [SmartPtr](../) som pekar på angivet objekt, eller konverterar en rå pekare till [SmartPtr](../).

```cpp
System::SmartPtr<T>::SmartPtr(Pointee_ *object, SmartPtrMode mode=SmartPtrMode::Shared)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| objekt | Pointee_ * | Pointee. |
| läge | SmartPtrMode | Pekarläge. |

## Se även

* Typedef [Pointee_](../pointee_/)
* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(SmartPtr_\&&, SmartPtrMode) constructor


Flyttar och konstruerar ett [SmartPtr](../)-objekt. Byter i praktiken två pekare, om de har samma läge. x kan vara oanvändbar efter anropet.

```cpp
System::SmartPtr<T>::SmartPtr(SmartPtr_ &&x, SmartPtrMode mode=SmartPtrMode::Shared) noexcept
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| x | SmartPtr_\&& | Pekare att flytta. |
| läge | SmartPtrMode | Pekarläge. |

## Se även

* Typedef [SmartPtr_](../smartptr_/)
* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(SmartPtrMode) constructor


Skapar ett [SmartPtr](../)-objekt med önskat läge.

```cpp
System::SmartPtr<T>::SmartPtr(SmartPtrMode mode)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| läge | SmartPtrMode | Pekarläge. |

## Se även

* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::SmartPtr(std::nullptr_t, SmartPtrMode) constructor


Skapar null-pekare [SmartPtr](../) objekt i önskat läge.

```cpp
System::SmartPtr<T>::SmartPtr(std::nullptr_t=nullptr, SmartPtrMode mode=SmartPtrMode::Shared)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| läge | std::nullptr_t | Pekarläge. |

## Se även

* Enum [SmartPtrMode](../../smartptrmode/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
