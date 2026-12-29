---
title: "Método System::AsCast"
linktitle: "AsCast"
second_title: "Aspose.Font para C++"
description: "Método System::AsCast. Convierte el tipo origen al tipo resultado usando la conversión del operador ''as''. Se usa para convertir entre arreglos en C++."
type: docs
weight: 14900
url: /es/cpp/system/ascast/
---
## System::AsCast(const Source\&) method


Convierte el tipo origen al tipo resultado usando la conversión del operador 'as'. Se usa para convertir entre arreglos.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Array, typename CastResult<Result>::type> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado de la conversión. Devuelve nullptr si no hay conversión disponible para ningún elemento del arreglo.

## Ver también

* Class [Array](../array/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Utilizado para el caso de nullptr.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Null, typename CastResult<Result>::type> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado del casting.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Utilizado para desempaquetar cadenas.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::UnboxingToString, Result> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado del casting.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Utilizado para empaquetar un objeto común.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Boxing, typename CastResult<Result>::type> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado del casting.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Utilizado para empaquetar un objeto común.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::InterfaceBoxing, typename CastResult<Result>::type> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado del casting.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Utilizado para empaquetar un objeto anulable.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::NullableBoxing, Result> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado del casting.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Desempaquetado inválido a un tipo no objeto.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::InvalidUnboxing, Result> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

Siempre devuelve null.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Desempaquetado inválido a un tipo no objeto.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::InterfaceUnboxingToNullable, Result> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

Siempre devuelve null.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Utilizado para desempaquetar un objeto a un tipo anulable.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::UnboxingToNullable, Result> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado del casting. Devuelve un anulable vacío si no hay conversión disponible.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Utilizado cuando tanto el origen como el resultado son punteros inteligentes (con explícito [SmartPtr<...>](../smartptr/) en el tipo de resultado).

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::PointerToPointer, Result> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado del casting. Devuelve nullptr si no hay conversión disponible.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Utilizado cuando tanto el origen como el resultado son punteros inteligentes.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Pointer, typename CastResult<Result>::type> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado del casting. Devuelve nullptr si no hay conversión disponible.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Utilizado para convertir un objeto a una excepción.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::ObjectToException, Result> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado del casting. Devuelve nullptr si no hay conversión disponible.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Utilizado para envoltorios de excepciones.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Exception, Result> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado del casting. Devuelve nullptr si no hay conversión disponible.

## Ver también

* Typedef [Exception](../exception/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Utilizado cuando los tipos de origen y de resultado son los mismos.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::None, Result> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado del casting.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
## System::AsCast(const Source\&) method


Convierte el tipo de origen al tipo de resultado usando el casting del operador 'as'. Utilizado cuando se necesita un casting simple similar a un constructor.

```cpp
template<typename Result,typename Source> std::enable_if_t<Details::CastType<Source, Result>::Static, Result> System::AsCast(const Source &value)
```


| Parámetro | Descripción |
| --- | --- |
| Origen | El tipo origen. |
| Resultado | El tipo resultado. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const Source\& | [Object](../object/) para convertir. |

### ReturnValue

El resultado del casting.

## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
