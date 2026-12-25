---
title: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate method"
linktitle: "MulticastDelegate"
second_title: "Aspose.Font für C++"
description: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate method. Konstruiert eine leere Sammlung in C++."
type: docs
weight: 100
url: /de/cpp/system/multicastdelegate_returntype(argumenttypes...)_/multicastdelegate/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate() method


Konstruiert eine leere Sammlung.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate()
```

## Siehe auch

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback\&&) method


Konstruiert eine Instanz und legt den angegebenen Delegaten in die Delegaten-Sammlung.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback &&initial)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| initial | Callback\&& | Ein Delegat, der in die Delegatensammlung eingefügt werden soll |

## Siehe auch

* Typedef [Callback](../callback/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate\&) method


Führt eine flache Kopie der Delegatensammlung durch.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate &o)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| o | const MulticastDelegate\& | Eine Instanz der MulticastDelegate-Klasse, aus der die Delegatensammlung kopiert werden soll. |

## Siehe auch

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(F\&&) method


Konstruiert eine Instanz und legt das angegebene Callable in die Delegaten-Sammlung. Akzeptiert Lambdas, Funktoren und jedes Callable, das in std::function<ReturnType(ArgumentTypes...)> konvertierbar ist.

```cpp
template<class F,typename std::enable_if< !std::is_same< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_convertible< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_same< typename std::decay< F >::type, std::nullptr_t >::value &&std::is_convertible< decltype(std::declval< typename std::decay< F >::type & >()(std::declval< ArgumentTypes >()...)), ReturnType >::value,int,::type> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(F &&arg)
```


| Parameter | Beschreibung |
| --- | --- |
| F | Der Typ des Aufrufbaren; er muss mit der Argumentliste des Delegaten aufrufbar sein und einen Wert zurückgeben, der in den Rückgabetyp des Delegaten konvertierbar ist. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg | F\&& | Ein Aufrufbares, das in die Delegatensammlung eingefügt werden soll |

## Siehe auch

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate\&&) method


Move‑Konstruktor.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate &&o) noexcept
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| o | MulticastDelegate\&& | Eine Instanz der Klasse MulticastDelegate, aus der die Delegatensammlung verschoben werden soll. |

## Siehe auch

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function\<ReturnType(ArgumentTypes...)>) method


Konstruiert eine Instanz und legt den angegebenen Wert in die Delegaten-Sammlung.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function<ReturnType(ArgumentTypes...)> arg)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg | std::function\<ReturnType(ArgumentTypes...)> | Ein Wert, der in die Delegatensammlung eingefügt werden soll |

## Siehe auch

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t) method


Entspricht dem Standardkonstruktor.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t)
```

## Siehe auch

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(T) method


Konstruiert eine Instanz und legt den angegebenen Wert in die Delegaten-Sammlung.

```cpp
template<class T,typename> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(T arg)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Typ des Wertes, der in die Delegatensammlung der neu erstellten Instanz eingefügt wird; der Typ muss in den [Callback](../callback/)-Typ konvertierbar sein. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg | T | Ein Wert, der in die Delegatensammlung eingefügt werden soll |

## Siehe auch

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
