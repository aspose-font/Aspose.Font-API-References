---
title: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate méthode"
linktitle: "MulticastDelegate"
second_title: "Aspose.Font pour C++"
description: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate méthode. Construit une collection vide en C++."
type: docs
weight: 100
url: /fr/cpp/system/multicastdelegate_returntype(argumenttypes...)_/multicastdelegate/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate() method


Construit une collection vide.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate()
```

## Voir aussi

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback\&&) method


Construit une instance et ajoute le délégué spécifié à la collection de délégués.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback &&initial)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| initial | Callback\&& | Un délégué à ajouter à la collection de délégués |

## Voir aussi

* Typedef [Callback](../callback/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate\&) method


Effectue une copie superficielle de la collection de délégués.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate &o)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| o | const MulticastDelegate\& | Une instance de la classe MulticastDelegate dont il faut copier la collection de délégués. |

## Voir aussi

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(F\&&) method


Construit une instance et ajoute l'objet appelable spécifié à la collection de délégués. Accepte les lambdas, les foncteurs et tout appelable convertible en `std::function<ReturnType(ArgumentTypes...)>`.

```cpp
template<class F,typename std::enable_if< !std::is_same< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_convertible< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_same< typename std::decay< F >::type, std::nullptr_t >::value &&std::is_convertible< decltype(std::declval< typename std::decay< F >::type & >()(std::declval< ArgumentTypes >()...)), ReturnType >::value,int,::type> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(F &&arg)
```


| Paramètre | Description |
| --- | --- |
| F | Le type de l'appelable ; il doit être invoquable avec la liste d'arguments du délégué et retourner une valeur convertible au type de retour du délégué. |

| Paramètre | Type | Description |
| --- | --- | --- |
| arg | F\&& | Un appelable à ajouter à la collection de délégués |

## Voir aussi

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate\&&) method


Constructeur de déplacement.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate &&o) noexcept
```


| Paramètre | Type | Description |
| --- | --- | --- |
| o | MulticastDelegate\&& | Une instance de la classe MulticastDelegate d'où déplacer la collection de délégués. |

## Voir aussi

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function\<ReturnType(ArgumentTypes...)>) method


Construit une instance et ajoute la valeur spécifiée à la collection de délégués.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function<ReturnType(ArgumentTypes...)> arg)
```


| Paramètre | Type | Description |
| --- | --- | --- |
| arg | std::function\<ReturnType(ArgumentTypes...)> | Une valeur à ajouter à la collection de délégués |

## Voir aussi

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t) method


Équivalent au constructeur par défaut.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t)
```

## Voir aussi

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(T) method


Construit une instance et ajoute la valeur spécifiée à la collection de délégués.

```cpp
template<class T,typename> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(T arg)
```


| Paramètre | Description |
| --- | --- |
| T | Type de la valeur à ajouter à la collection de délégués de l'instance nouvellement construite ; le type doit être convertible au type [Callback](../callback/). |

| Paramètre | Type | Description |
| --- | --- | --- |
| arg | T | Une valeur à ajouter à la collection de délégués |

## Voir aussi

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
