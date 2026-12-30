---
title: "System::IterateOver Methode"
linktitle: "IteriereÜber"
second_title: "Aspose.Font für C++"
description: "System::IterateOver Methode. Diese Funktions‑Eigenschaft wickelt ein aufzählbares (oder iterierbares) Objekt ein, sodass es mit einer range‑based for‑Schleife verwendet werden kann. Diese Überladung für Enumerable ohne begin()‑ und end()‑Methoden mit Zieltyp‑Argument für (auto& value : IterateOver<SomeType>(enumerable)) in C++."
type: docs
weight: 25000
url: /de/cpp/system/iterateover/
---
## System::IterateOver(const Enumerable *) method


Diese Funktions‑Eigenschaft wickelt ein aufzählbares (oder iterierbares) Objekt ein, sodass es mit einer range‑based for‑Schleife verwendet werden kann. Diese Überladung für Enumerable ohne begin()‑ und end()‑Methoden mit Zieltyp‑Argument für (auto& value : IterateOver<SomeType>(enumerable)).

```cpp
template<typename T,typename Enumerable> std::enable_if_t<!IsSmartPtr<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, T, Enumerable *>> System::IterateOver(const Enumerable *enumerable)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Zieltyp, der vom Iterator zurückgegeben werden muss |
| Aufzählbar | Der Typ eines umwickelten Objekts |

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(const Enumerable *) method


Diese Funktions‑Eigenschaft wickelt ein aufzählbares (oder iterierbares) Objekt ein, sodass es mit einer range‑based for‑Schleife verwendet werden kann. Diese Überladung für Enumerable mit dem Standard‑Zieltyp.

```cpp
template<typename Enumerable> std::enable_if_t<!IsSmartPtr<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, Details::ValueTypeOfEnumerable<Enumerable>, Enumerable *>> System::IterateOver(const Enumerable *enumerable)
```


| Parameter | Beschreibung |
| --- | --- |
| Aufzählbar | Der Typ eines umwickelten Objekts |

## Siehe auch

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Diese Funktions‑Eigenschaft wickelt ein aufzählbares (oder iterierbares) Objekt ein, sodass es mit einer range‑based for‑Schleife verwendet werden kann. Diese Überladung für Enumerable mit begin()‑ und end()‑Methoden mit anderem Zieltyp und dem ursprünglichen value_type des Iterators.

```cpp
template<typename T,typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value &&!std::is_same<typename Details::ReturnTypeTrait<T>::ReturnType, Details::IterableValueType<Enumerable>>::value, Details::CppIteratorAdapter<Enumerable, T>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Parameter | Beschreibung |
| --- | --- |
| Aufzählbar | Der Typ eines umwickelten Objekts |
| T | Der Zieltyp, der vom Iterator zurückgegeben werden muss |

## Siehe auch

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Diese Funktions‑Eigenschaft wickelt ein aufzählbares (oder iterierbares) Objekt ein, sodass es mit einer range‑based for‑Schleife verwendet werden kann. Diese Überladung für Enumerable mit begin()‑ und end()‑Methoden, bei der der Zieltyp dem ursprünglichen value_type des Iterators entspricht.

```cpp
template<typename T,typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value &&std::is_same<typename Details::ReturnTypeTrait<T>::ReturnType, Details::IterableValueType<Enumerable>>::value, System::SmartPtr<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Parameter | Beschreibung |
| --- | --- |
| Aufzählbar | Der Typ eines umwickelten Objekts |
| T | Der Zieltyp, der vom Iterator zurückgegeben werden muss |

## Siehe auch

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Diese Funktions‑Eigenschaft wickelt ein aufzählbares (oder iterierbares) Objekt ein, sodass es mit einer range‑based for‑Schleife verwendet werden kann. Diese Überladung für Enumerable mit begin()‑ und end()‑Methoden, bei der der Standard‑Zieltyp‑Parameter für (auto& value : IterateOver(enumerable)) verwendet wird.

```cpp
template<typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value, System::SmartPtr<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Parameter | Beschreibung |
| --- | --- |
| Aufzählbar | Der Typ eines umwickelten Objekts |

## Siehe auch

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Diese Funktions‑Eigenschaft umschließt ein aufzählbares (oder iterierbares) Objekt, sodass es mit einer bereichsbasierten for‑Schleife verwendet werden kann. Diese Überladung für Enumerable ohne begin()‑ und end()‑Methoden mit Standard‑Zieltyp‑Argument für (auto& value : IterateOver(enumerable)) entspricht dem folgenden C#‑Code foreach (var value in enumerable).

```cpp
template<typename Enumerable> std::enable_if_t<!Details::IsIterable<Enumerable>::value, Details::EnumeratorAdapter<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Parameter | Beschreibung |
| --- | --- |
| Aufzählbar | Der Typ eines umwickelten Objekts |

## Siehe auch

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Diese Funktions‑Eigenschaft wickelt ein aufzählbares (oder iterierbares) Objekt ein, sodass es mit einer range‑based for‑Schleife verwendet werden kann. Diese Überladung für Enumerable ohne begin()‑ und end()‑Methoden mit Zieltyp‑Argument für (auto& value : IterateOver<SomeType>(enumerable)).

```cpp
template<typename T,typename Enumerable> std::enable_if_t<!Details::IsIterable<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, T>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Zieltyp, der vom Iterator zurückgegeben werden muss |
| Aufzählbar | Der Typ eines umwickelten Objekts |

## Siehe auch

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
