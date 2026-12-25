---
title: "System::Buffer::SetByte méthode"
linktitle: "SetByte"
second_title: "Aspose.Font pour C++"
description: "System::Buffer::SetByte méthode. Interprète le tableau typé spécifié comme un tableau d'octets brut et définit la valeur d'octet spécifiée à l'offset d'octet indiqué en C++."
type: docs
weight: 400
url: /fr/cpp/system/buffer/setbyte/
---
## Buffer::SetByte(const SharedPtr\<Array\<T\>\>\&, int, uint8_t) method


Interprète le tableau typé spécifié comme un tableau brut d'octets et définit la valeur d'octet spécifiée à l'offset d'octet spécifié.

```cpp
template<typename T> static void System::Buffer::SetByte(const SharedPtr<Array<T>> &array, int index, uint8_t value)
```


| Paramètre | Description |
| --- | --- |
| T | Le type des éléments du tableau |

| Paramètre | Type | Description |
| --- | --- | --- |
| array | const SharedPtr\<Array\<T\>\>\& | Le tableau cible |
| indice | int | Décalage basé sur zéro de l'octet à définir |
| valeur | uint8_t | Valeur d'octet à définir |

## Voir aussi

* Typedef [SharedPtr](../../sharedptr/)
* Class [Array](../../array/)
* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::SetByte(const System::Details::ArrayView\<T\>\&, int, uint8_t) method


Interprète le tableau typé spécifié comme un tableau brut d'octets et définit la valeur d'octet spécifiée à l'offset d'octet spécifié.

```cpp
template<typename T> static void System::Buffer::SetByte(const System::Details::ArrayView<T> &array, int index, uint8_t value)
```


| Paramètre | Description |
| --- | --- |
| T | Le type des éléments du tableau |

| Paramètre | Type | Description |
| --- | --- | --- |
| array | const System::Details::ArrayView\<T\>\& | La vue du tableau cible |
| indice | int | Décalage basé sur zéro de l'octet à définir |
| valeur | uint8_t | Valeur d'octet à définir |

## Voir aussi

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## Buffer::SetByte(const System::Details::StackArray\<T, N\>\&, int, uint8_t) method


Interprète le tableau typé spécifié comme un tableau brut d'octets et définit la valeur d'octet spécifiée à l'offset d'octet spécifié.

```cpp
template<typename T,std::size_t> static void System::Buffer::SetByte(const System::Details::StackArray<T, N> &array, int index, uint8_t value)
```


| Paramètre | Description |
| --- | --- |
| T | Le type des éléments du tableau |
| N | La taille du tableau de pile |

| Paramètre | Type | Description |
| --- | --- | --- |
| array | const System::Details::StackArray\<T, N\>\& | Le tableau de pile cible |
| indice | int | Décalage basé sur zéro de l'octet à définir |
| valeur | uint8_t | Valeur d'octet à définir |

## Voir aussi

* Class [Buffer](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
