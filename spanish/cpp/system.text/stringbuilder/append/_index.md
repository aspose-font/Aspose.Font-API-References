---
title: "System::Text::StringBuilder::Append método"
linktitle: "Añadir"
second_title: "Aspose.Font para C++"
description: "System::Text::StringBuilder::Append método. Añade un carácter al builder en C++."
type: docs
weight: 300
url: /es/cpp/system.text/stringbuilder/append/
---
## StringBuilder::Append(char_t) method


Añade un carácter al builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(char_t c)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| c | char_t | Valor del carácter. |

### ReturnValue

Este puntero.

## Ver también

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(char_t, int) method


Añade caracteres al builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(char_t c, int count)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| c | char_t | Valor del carácter. |
| conteo | int | Cuántas veces repetir el carácter insertado. |

### ReturnValue

Este puntero.

## Ver también

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const ArrayPtr\<char_t\>\&) method


Agrega la matriz de caracteres al builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const ArrayPtr<char_t> &arr)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arr | const ArrayPtr\<char_t\>\& | Caracteres a añadir. |

### ReturnValue

Este puntero.

## Ver también

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const ArrayPtr\<char_t\>\&, int, int) method


Agrega una porción de la matriz de caracteres al builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const ArrayPtr<char_t> &arr, int startIndex, int charCount)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arr | const ArrayPtr\<char_t\>\& | Caracteres a añadir. |
| startIndex | int | Índice inicial de la porción. |
| charCount | int | Longitud de la porción. |

### ReturnValue

Este puntero.

## Ver también

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const SharedPtr\<StringBuilder\>\&) method


Agrega el contenido del builder al builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const SharedPtr<StringBuilder> &builder)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| builder | const SharedPtr\<StringBuilder\>\& | Builder del cual añadir contenido. |

### ReturnValue

Este puntero.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const SharedPtr\<T\>\&) method


Agrega la representación en cadena del objeto al builder.

```cpp
template<class T> StringBuilder * System::Text::StringBuilder::Append(const SharedPtr<T> &obj)
```


| Parámetro | Descripción |
| --- | --- |
| T | [Object](../../../system/object/) tipo. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| obj | const SharedPtr\<T\>\& | [Object](../../../system/object/) para serializar y agregar. |

### ReturnValue

Este puntero.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const String\&) method


Agrega la cadena al builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const String &str)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| str | const String\& | [String](../../../system/string/) para añadir. |

### ReturnValue

Este puntero.

## Ver también

* Class [String](../../../system/string/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(const String\&, int, int) method


Agrega una porción de cadena al builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(const String &str, int startIndex, int charCount)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| str | const String\& | [String](../../../system/string/) para añadir. |
| startIndex | int | Índice inicial de la porción. |
| charCount | int | Longitud de la porción. |

### ReturnValue

Este puntero.

## Ver también

* Class [String](../../../system/string/)
* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(double) method


Agrega un valor de punto flotante al builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(double df)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| df | double | Valor para serializar y agregar. |

### ReturnValue

Este puntero.

## Ver también

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(E) method


Agrega la representación en cadena del valor enum al builder.

```cpp
template<class E> std::enable_if<std::is_enum<E>::value, StringBuilder *>::type System::Text::StringBuilder::Append(E e)
```


| Parámetro | Descripción |
| --- | --- |
| E | [Enum](../../../system/enum/) tipo. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| e | E | Valor para serializar y agregar. |

### ReturnValue

Este puntero.

## Ver también

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(float) method


Agrega un valor de punto flotante al builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(float f)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| f | float | Valor para serializar y agregar. |

### ReturnValue

Este puntero.

## Ver también

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(int) method


Agrega un valor entero al builder.

```cpp
StringBuilder * System::Text::StringBuilder::Append(int i)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| i | int | Valor para serializar y agregar. |

### ReturnValue

Este puntero.

## Ver también

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## StringBuilder::Append(T) method


Agrega un valor aritmético al builder.

```cpp
template<typename T> std::enable_if<std::is_arithmetic<T>::value, StringBuilder *>::type System::Text::StringBuilder::Append(T value)
```


| Parámetro | Descripción |
| --- | --- |
| T | Tipo aritmético. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | T | Valor para serializar y agregar. |

### ReturnValue

Este puntero.

## Ver también

* Class [StringBuilder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
