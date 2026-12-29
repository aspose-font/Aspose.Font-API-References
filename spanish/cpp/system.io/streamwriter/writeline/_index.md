---
title: "System::IO::StreamWriter::WriteLine método"
linktitle: "WriteLine"
second_title: "Aspose.Font para C++"
description: "System::IO::StreamWriter::WriteLine método. Escribe caracteres de terminación de línea al flujo en C++."
type: docs
weight: 1100
url: /es/cpp/system.io/streamwriter/writeline/
---
## StreamWriter::WriteLine() method


Escribe caracteres terminadores de línea en el flujo.

```cpp
void System::IO::StreamWriter::WriteLine() override
```

## Ver también

* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::WriteLine(const ArrayPtr\<char_t\>\&) method


Escribe todos los caracteres del arreglo especificado, seguido de los caracteres de terminación de línea, en el flujo.

```cpp
void System::IO::StreamWriter::WriteLine(const ArrayPtr<char_t> &buffer) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| búfer | const ArrayPtr\<char_t\>\& | La matriz que contiene los caracteres a escribir |

## Ver también

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::WriteLine(const ArrayPtr\<char_t\>\&, int32_t, int32_t) method


Escribe el subrango especificado de caracteres UTF-16 del arreglo de caracteres especificado, seguido de los caracteres de terminación de línea, en el flujo.

```cpp
void System::IO::StreamWriter::WriteLine(const ArrayPtr<char_t> &buffer, int32_t index, int32_t count) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| búfer | const ArrayPtr\<char_t\>\& | La matriz que contiene los caracteres a escribir |
| índice | int32_t | Un índice basado en 0 del elemento en **buffer** en el que comienza el subrango a escribir |
| conteo | int32_t | El número de caracteres en el subrango a escribir; -1 especifica que el subrango termina donde termina la matriz **buffer** |

## Ver también

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::WriteLine(const char_t *) method


Escribe la cadena C especificada, seguida de los caracteres de terminación de línea, en el flujo.

```cpp
void System::IO::StreamWriter::WriteLine(const char_t *buffer) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| búfer | const char_t * | La c-string a escribir |

## Ver también

* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::WriteLine(const SharedPtr\<Object\>\&) method


Escribe la representación en cadena del objeto especificado seguida de los caracteres terminadores de línea en el flujo.

```cpp
void System::IO::StreamWriter::WriteLine(const SharedPtr<Object> &obj) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| obj | const SharedPtr\<Object\>\& | El objeto a escribir |

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::WriteLine(const String\&) method


Escribe la cadena especificada, seguida de los caracteres de terminación de línea, en el flujo.

```cpp
void System::IO::StreamWriter::WriteLine(const String &value) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | const String\& | La cadena a escribir |

## Ver también

* Class [String](../../../system/string/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamWriter::WriteLine(const System::SharedPtr\<T\>\&) method


Escribe la representación en cadena del objeto especificado seguida de los caracteres terminadores de línea en el flujo.

```cpp
template<typename T> void System::IO::StreamWriter::WriteLine(const System::SharedPtr<T> &obj)
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo del objeto |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| obj | const System::SharedPtr\<T\>\& | El objeto a escribir |

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [StreamWriter](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
