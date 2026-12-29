---
title: "Constructeur System::ReadOnlySpan::ReadOnlySpan"
linktitle: "ReadOnlySpan"
second_title: "Aspose.Font pour C++"
description: "Constructeur System::ReadOnlySpan::ReadOnlySpan. Construit un span en lecture seule vide en C++."
type: docs
weight: 100
url: /fr/cpp/system/readonlyspan/readonlyspan/
---
## ReadOnlySpan::ReadOnlySpan() constructor


Construit un span en lecture seule vide.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan()
```

## Voir aussi

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const Span\<T\>\&) constructor


Construit un span en lecture seule à partir d'un span ordinaire.

```cpp
System::ReadOnlySpan<T>::ReadOnlySpan(const Span<T> &span)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| span | const Span\<T\>\& | Le span dont il faut créer une vue en lecture seule. |

## Voir aussi

* Class [Span](../../span/)
* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## ReadOnlySpan::ReadOnlySpan(const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&)) constructor


Construit un span en lecture seule à partir d'un littéral de chaîne.

```cpp
template<std::size_t,typename T1> System::ReadOnlySpan<T>::ReadOnlySpan(const typename std::enable_if<std::is_same<T1, uint8_t>::value, char>::type(&array)[N])
```


| Paramètre | Description |
| --- | --- |
| N | Taille littérale. |
| T1 | Type SFINAE Serice. |

| Paramètre | Type | Description |
| --- | --- | --- |
| array | const typename std::enable_if\<std::is_same\<T1, uint8_t\>::value, char\>::type(&) | Le span dont il faut créer une vue en lecture seule. |

## Voir aussi

* Class [ReadOnlySpan](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
