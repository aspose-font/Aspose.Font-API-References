---
title: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate metodo"
linktitle: "MulticastDelegate"
second_title: "Aspose.Font per C++"
description: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate metodo. Costruisce una raccolta vuota in C++."
type: docs
weight: 100
url: /it/cpp/system/multicastdelegate_returntype(argumenttypes...)_/multicastdelegate/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate() method


Costruisce una raccolta vuota.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate()
```

## Vedi anche

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback\&&) method


Costruisce un'istanza e inserisce il delegato specificato nella raccolta di delegati.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback &&initial)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| iniziale | Callback\&& | Un delegato da inserire nella raccolta di delegati |

## Vedi anche

* Typedef [Callback](../callback/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate\&) method


Esegue una copia superficiale della raccolta di delegati.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate &o)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| o | const MulticastDelegate\& | Un'istanza della classe MulticastDelegate da cui copiare la raccolta di delegati. |

## Vedi anche

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(F\&&) method


Costruisce un'istanza e inserisce il callable specificato nella raccolta di delegati. Accetta lambda, functor e qualsiasi callable convertibile in std::function<ReturnType(ArgumentTypes...)>.

```cpp
template<class F,typename std::enable_if< !std::is_same< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_convertible< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_same< typename std::decay< F >::type, std::nullptr_t >::value &&std::is_convertible< decltype(std::declval< typename std::decay< F >::type & >()(std::declval< ArgumentTypes >()...)), ReturnType >::value,int,::type> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(F &&arg)
```


| Parametro | Descrizione |
| --- | --- |
| F | Il tipo del callable; deve essere invocabile con l'elenco degli argomenti del delegato e restituire un valore convertibile al tipo di ritorno del delegato. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg | F\&& | Un callable da inserire nella raccolta di delegati |

## Vedi anche

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate\&&) method


Costruttore di spostamento.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate &&o) noexcept
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| o | MulticastDelegate\&& | Un'istanza della classe MulticastDelegate da cui spostare la raccolta di delegati. |

## Vedi anche

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function\<ReturnType(ArgumentTypes...)>) method


Costruisce un'istanza e inserisce il valore specificato nella raccolta di delegati.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function<ReturnType(ArgumentTypes...)> arg)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg | std::function\<ReturnType(ArgumentTypes...)> | Un valore da inserire nella raccolta di delegati |

## Vedi anche

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t) method


Equivalente al costruttore predefinito.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t)
```

## Vedi anche

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(T) method


Costruisce un'istanza e inserisce il valore specificato nella raccolta di delegati.

```cpp
template<class T,typename> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(T arg)
```


| Parametro | Descrizione |
| --- | --- |
| T | Tipo del valore da inserire nella raccolta di delegati della nuova istanza costruita; il tipo deve essere convertibile al tipo [Callback](../callback/). |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg | T | Un valore da inserire nella raccolta di delegati |

## Vedi anche

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
