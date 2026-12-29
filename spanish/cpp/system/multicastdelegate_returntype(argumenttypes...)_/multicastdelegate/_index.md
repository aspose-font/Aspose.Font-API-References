---
title: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate method"
linktitle: "MulticastDelegate"
second_title: "Aspose.Font para C++"
description: "System::MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate method. Construye una colección vacía en C++."
type: docs
weight: 100
url: /es/cpp/system/multicastdelegate_returntype(argumenttypes...)_/multicastdelegate/
---
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate() method


Construye una colección vacía.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate()
```

## Ver también

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback\&&) method


Construye una instancia y coloca el delegado especificado en la colección de delegados.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(Callback &&initial)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| inicial | Callback\\&& | Un delegado para agregar a la colección de delegados |

## Ver también

* Typedef [Callback](../callback/)
* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate\&) method


Realiza una copia superficial de la colección de delegados.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(const MulticastDelegate &o)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| o | const MulticastDelegate\& | Una instancia de la clase MulticastDelegate desde la cual copiar la colección de delegados. |

## Ver también

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(F\&&) method


Construye una instancia y coloca el callable especificado en la colección de delegados. Acepta lambdas, functors y cualquier callable convertible a std::function<ReturnType(ArgumentTypes...)>.

```cpp
template<class F,typename std::enable_if< !std::is_same< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_convertible< typename std::decay< F >::type, MulticastDelegate >::value &&!std::is_same< typename std::decay< F >::type, std::nullptr_t >::value &&std::is_convertible< decltype(std::declval< typename std::decay< F >::type & >()(std::declval< ArgumentTypes >()...)), ReturnType >::value,int,::type> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(F &&arg)
```


| Parámetro | Descripción |
| --- | --- |
| F | El tipo del callable; debe ser invocable con la lista de argumentos del delegado y devolver un valor convertible al tipo de retorno del delegado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg | F\&& | Un callable para agregar a la colección de delegados |

## Ver también

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate\&&) method


Constructor de movimiento.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(MulticastDelegate &&o) noexcept
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| o | MulticastDelegate\&& | Una instancia de la clase MulticastDelegate de la cual mover la colección de delegados. |

## Ver también

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function\<ReturnType(ArgumentTypes...)>) method


Construye una instancia y coloca el valor especificado en la colección de delegados.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::function<ReturnType(ArgumentTypes...)> arg)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg | std::function\\<ReturnType(ArgumentTypes...)> | Un valor para agregar a la colección de delegados |

## Ver también

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t) method


Equivalente al constructor por defecto.

```cpp
System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(std::nullptr_t)
```

## Ver también

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
## MulticastDelegate< ReturnType(ArgumentTypes...)>::MulticastDelegate(T) method


Construye una instancia y coloca el valor especificado en la colección de delegados.

```cpp
template<class T,typename> System::MulticastDelegate<ReturnType(ArgumentTypes...)>::MulticastDelegate(T arg)
```


| Parámetro | Descripción |
| --- | --- |
| T | Tipo del valor que se agrega a la colección de delegados de la instancia recién construida; el tipo debe ser convertible al tipo [Callback](../callback/). |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg | T | Un valor para agregar a la colección de delegados |

## Ver también

* Class [MulticastDelegate< ReturnType(ArgumentTypes...)>](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
