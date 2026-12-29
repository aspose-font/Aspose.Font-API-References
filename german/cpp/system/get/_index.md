---
title: "System::Get Methode"
linktitle: "Get"
second_title: "Aspose.Font für C++"
description: "System::Get Methode. Funktion, um das N-te Element eines Tupels zu erhalten. Überladung für Basisobjekt in C++."
type: docs
weight: 22300
url: /de/cpp/system/get/
---
## System::Get(const SharedPtr\<Object\>\&) method


Funktion, um das N-te Element eines Tupels zu erhalten. Überladung für Basisobjekt.

```cpp
template<std::size_t> auto System::Get(const SharedPtr<Object> &object)
```


| Parameter | Beschreibung |
| --- | --- |
| N | Elementindex. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Objekt | const SharedPtr\<Object\>\& | Objekt zum Inspizieren. |

### ReturnValue

Wert des N-ten Tupel-Elements, in Objekt umgewandelt.

## Siehe auch

* Typedef [SharedPtr](../sharedptr/)
* Class [Object](../object/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const SharedPtr\<T\>\&) method


Funktion, um das N-te Element eines Tupels zu erhalten. Überladung für Shared Pointers.

```cpp
template<std::size_t,typename T> auto System::Get(const SharedPtr<T> &pointer)
```


| Parameter | Beschreibung |
| --- | --- |
| N | Elementindex. |
| T | Typ des inspizierten Objekts. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Objekt | const SharedPtr\<T\>\& | Objekt zum Inspizieren. |

### ReturnValue

Wert des N‑ten Tupel-Elements.

## Siehe auch

* Typedef [SharedPtr](../sharedptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const T\&) method


Funktion, um das gegebene N‑te Element eines Tupels zu erhalten. Überladung für Objekte mit Deconstruct‑Methode.

```cpp
template<std::size_t,typename T> auto System::Get(const T &object)
```


| Parameter | Beschreibung |
| --- | --- |
| N | Elementindex. |
| T | Typ des inspizierten Objekts. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Objekt | const T\& | Objekt zum Inspizieren. |

### ReturnValue

Wert des N‑ten Tupel-Elements.

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(const ValueTuple\<Args...\>\&) method


Gibt das N‑te Element eines Wert‑Tupels zurück.

```cpp
template<std::size_t,typename...> auto System::Get(const ValueTuple<Args...> &tuple)
```


| Parameter | Beschreibung |
| --- | --- |
| N | Elementindex. |
| Args | Tupel‑Elemente. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Tupel | const ValueTuple\<Args...\>\& | Tupel, aus dem das Element erhalten werden soll. |

### ReturnValue

Wert des N‑ten Tupel-Elements.

## Siehe auch

* Class [ValueTuple](../valuetuple/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(T\&, const Index\&) method


Implementierung für collection[index]-Ausdrücke.

```cpp
template<typename T> auto & System::Get(T &collection, const Index &index)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Sammlungstyp. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Sammlung | T\& | Sammlungsobjekt. |
| index | const Index\& | Elementindex vom Typ [System.Index](../index/). |

### ReturnValue

Sammlungs‑Element am berechneten Offset.

## Siehe auch

* Class [Index](../index/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::Get(T\&, const Range\&) method


Gibt einen Ausschnitt der angegebenen Sammlung zurück, definiert durch den bereitgestellten Bereich.

```cpp
template<typename T> auto System::Get(T &collection, const Range &range)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Sammlung | T\& | Die zu schneidende Sammlung. |
| Bereich | const Range\& | Der Bereich, der die Grenzen des Ausschnitts angibt. |

### ReturnValue

Eine Ansicht oder ein Ausschnitt der Sammlung ab dem berechneten Start‑Offset und der Länge.

## Siehe auch

* Class [Range](../range/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
