---
title: "Méthode System::IterateOver"
linktitle: "IterateOver"
second_title: "Aspose.Font pour C++"
description: "Méthode System::IterateOver. Cette fonction encapsule un objet enumerable (ou iterable) afin qu'il puisse être utilisé avec une boucle for basée sur les plages. Cette surcharge pour Enumerable sans méthodes begin(), end() avec un argument de type cible pour (auto& value : IterateOver<SomeType>(enumerable)) en C++."
type: docs
weight: 25000
url: /fr/cpp/system/iterateover/
---
## System::IterateOver(const Enumerable *) method


Cette fonction encapsule un objet enumerable (ou iterable) afin qu'il puisse être utilisé avec une boucle for basée sur les plages. Cette surcharge pour Enumerable sans méthodes begin(), end() avec un argument de type cible pour (auto& value : IterateOver<SomeType>(enumerable)).

```cpp
template<typename T,typename Enumerable> std::enable_if_t<!IsSmartPtr<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, T, Enumerable *>> System::IterateOver(const Enumerable *enumerable)
```


| Paramètre | Description |
| --- | --- |
| T | Le type cible, il doit être renvoyé par l'itérateur |
| Enumerable | Le type d'un objet encapsulé |

## Voir aussi

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(const Enumerable *) method


Cette fonction encapsule un objet enumerable (ou iterable) afin qu'il puisse être utilisé avec une boucle for basée sur les plages. Cette surcharge pour Enumerable avec le type cible par défaut.

```cpp
template<typename Enumerable> std::enable_if_t<!IsSmartPtr<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, Details::ValueTypeOfEnumerable<Enumerable>, Enumerable *>> System::IterateOver(const Enumerable *enumerable)
```


| Paramètre | Description |
| --- | --- |
| Enumerable | Le type d'un objet encapsulé |

## Voir aussi

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Cette fonction encapsule un objet enumerable (ou iterable) afin qu'il puisse être utilisé avec une boucle for basée sur les plages. Cette surcharge pour Enumerable avec les méthodes begin(), end() avec un type cible différent et le value_type original de l'itérateur.

```cpp
template<typename T,typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value &&!std::is_same<typename Details::ReturnTypeTrait<T>::ReturnType, Details::IterableValueType<Enumerable>>::value, Details::CppIteratorAdapter<Enumerable, T>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Paramètre | Description |
| --- | --- |
| Enumerable | Le type d'un objet encapsulé |
| T | Le type cible qui doit être renvoyé par l'itérateur |

## Voir aussi

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Cette fonction encapsule un objet enumerable (ou iterable) afin qu'il puisse être utilisé avec une boucle for basée sur les plages. Cette surcharge pour Enumerable avec les méthodes begin(), end() avec un type cible identique au value_type original de l'itérateur.

```cpp
template<typename T,typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value &&std::is_same<typename Details::ReturnTypeTrait<T>::ReturnType, Details::IterableValueType<Enumerable>>::value, System::SmartPtr<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Paramètre | Description |
| --- | --- |
| Enumerable | Le type d'un objet encapsulé |
| T | Le type cible qui doit être renvoyé par l'itérateur |

## Voir aussi

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Cette fonction encapsule un objet enumerable (ou iterable) afin qu'il puisse être utilisé avec une boucle for basée sur les plages. Cette surcharge pour Enumerable avec les méthodes begin(), end() avec un argument de type cible par défaut pour (auto& value : IterateOver(enumerable)).

```cpp
template<typename Enumerable> std::enable_if_t<Details::IsIterable<Enumerable>::value, System::SmartPtr<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Paramètre | Description |
| --- | --- |
| Enumerable | Le type d'un objet encapsulé |

## Voir aussi

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Cette fonction encapsule un objet enumerable (ou iterable) afin qu'il puisse être utilisé avec une boucle for basée sur les plages. Cette surcharge pour Enumerable sans méthodes begin(), end() avec un argument de type cible par défaut pour (auto& value : IterateOver(enumerable)) analogue au code C# suivant foreach (var value in enumerable).

```cpp
template<typename Enumerable> std::enable_if_t<!Details::IsIterable<Enumerable>::value, Details::EnumeratorAdapter<Enumerable>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Paramètre | Description |
| --- | --- |
| Enumerable | Le type d'un objet encapsulé |

## Voir aussi

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::IterateOver(System::SmartPtr\<Enumerable\>) method


Cette fonction encapsule un objet enumerable (ou iterable) afin qu'il puisse être utilisé avec une boucle for basée sur les plages. Cette surcharge pour Enumerable sans méthodes begin(), end() avec un argument de type cible pour (auto& value : IterateOver<SomeType>(enumerable)).

```cpp
template<typename T,typename Enumerable> std::enable_if_t<!Details::IsIterable<Enumerable>::value, Details::EnumeratorAdapter<Enumerable, T>> System::IterateOver(System::SmartPtr<Enumerable> enumerable)
```


| Paramètre | Description |
| --- | --- |
| T | Le type cible, il doit être renvoyé par l'itérateur |
| Enumerable | Le type d'un objet encapsulé |

## Voir aussi

* Class [SmartPtr](../smartptr/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
