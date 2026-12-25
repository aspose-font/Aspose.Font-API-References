---
title: "Metodo System::SmartPtr::Cast"
linktitle: "Cast"
second_title: "Aspose.Font per C++"
description: "Metodo System::SmartPtr::Cast. Converte il puntatore al tipo derivato usando dynamic_cast in C++."
type: docs
weight: 400
url: /it/cpp/system/smartptr/cast/
---
## SmartPtr::Cast() const method


Esegue il cast del puntatore al tipo derivato usando dynamic_cast.

```cpp
template<class Y,typename Check> std::enable_if_t<!Check::value &&!std::is_same<Y, T>::value &&!std::is_base_of<Y, T>::value, SmartPtr<Y>> System::SmartPtr<T>::Cast() const
```


| Parametro | Descrizione |
| --- | --- |
| Y | Tipo di destinazione dell'oggetto puntato. |
| Check | Flag per lanciare un'eccezione se la conversione non è disponibile. |

### ReturnValue

Puntatore di tipo modificato che è sempre in modalità condivisa. Restituisce nullptr se la conversione non è disponibile.

## Vedi anche

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::Cast() const method


Esegue il cast del puntatore al tipo derivato usando dynamic_cast.

```cpp
template<class Y,typename Check> std::enable_if_t<Check::value &&!std::is_same<Y, T>::value &&!std::is_base_of<Y, T>::value, SmartPtr<Y>> System::SmartPtr<T>::Cast() const
```


| Parametro | Descrizione |
| --- | --- |
| Y | Tipo di destinazione dell'oggetto puntato. |
| Check | Flag per lanciare un'eccezione se la conversione non è disponibile. |

### ReturnValue

Puntatore di tipo modificato che è sempre in modalità condivisa. Lancia InvalidCastException se la conversione non è disponibile.

## Vedi anche

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::Cast() const method


Esegue il cast del puntatore al tipo base usando static_cast.

```cpp
template<class Y,typename Check> std::enable_if_t<!std::is_same<Y, T>::value &&std::is_base_of<Y, T>::value, SmartPtr<Y>> System::SmartPtr<T>::Cast() const
```


| Parametro | Descrizione |
| --- | --- |
| Y | Tipo di destinazione dell'oggetto puntato. |
| Check | Flag per lanciare un'eccezione se la conversione non è disponibile. |

### ReturnValue

Puntatore di tipo modificato che è sempre in modalità condivisa.

## Vedi anche

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## SmartPtr::Cast() const method


Esegue il cast del puntatore al suo stesso tipo.

```cpp
template<class Y,typename Check> std::enable_if_t<std::is_same<Y, T>::value, SmartPtr<Y>> System::SmartPtr<T>::Cast() const
```


| Parametro | Descrizione |
| --- | --- |
| Y | Tipo di destinazione dell'oggetto puntato. |
| Check | Flag per lanciare un'eccezione se la conversione non è disponibile. |

### ReturnValue

Puntatore di tipo modificato che è sempre in modalità condivisa.

## Vedi anche

* Class [SmartPtr](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
