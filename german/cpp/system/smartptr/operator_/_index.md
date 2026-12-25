---
title: "System::SmartPtr::operator* method"
linktitle: "operator*"
second_title: "Aspose.Font für C++"
description: "System::SmartPtr::operator* method. Erhält eine Referenz auf das gepointerte Objekt. Stellt sicher, dass der Zeiger in C++ nicht null ist."
type: docs
weight: 2500
url: /de/cpp/system/smartptr/operator_/
---
## SmartPtr::operator* method


Liefert eine Referenz auf das referenzierte Objekt. Prüft, dass der Zeiger nicht null ist.

```cpp
Pointee_ & System::SmartPtr<T>::operator*() const
```


### ReturnValue

Referenz auf das gepointerte Objekt.

## Siehe auch

* Typedef [Pointee_](../pointee_/)
* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
---
Titel: System::SmartPtr::operator< method
Linktitel: operator<
second_title: Aspose.Font für C++
Beschreibung: 'System::SmartPtr::operator< method. Bietet weniger-Vergleichssemantik für die SmartPtr-Klasse in C++.'
type: docs
Gewicht: 2700
url: /cpp/system/smartptr/operator_/
---
## SmartPtr::operator<(SmartPtr\<Y\> const\&) const method


Bietet weniger-Vergleichssemantik für die Klasse [SmartPtr](../).

```cpp
template<class Y> bool System::SmartPtr<T>::operator<(SmartPtr<Y> const &x) const
```


| Parameter | Beschreibung |
| --- | --- |
| Y | Typ des Zeigers, mit dem der aktuelle verglichen wird. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| x | SmartPtr\<Y\> const\& | Zeiger, mit dem der aktuelle verglichen wird. |

### ReturnValue

Wahr, wenn das von [SmartPtr](../) referenzierte Objekt kleiner als x ist, andernfalls falsch.

## Siehe auch

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::operator<(Y *) const method


Bietet weniger-Vergleichssemantik für die Klasse [SmartPtr](../).

```cpp
template<class Y> bool System::SmartPtr<T>::operator<(Y *p) const
```


| Parameter | Beschreibung |
| --- | --- |
| Y | Typ des Zeigers, mit dem der aktuelle verglichen wird. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| p | Y * | Zeiger, mit dem der aktuelle verglichen wird. |

### ReturnValue

Wahr, wenn das von [SmartPtr](../) referenzierte Objekt kleiner als p ist, andernfalls falsch.

## Siehe auch

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
