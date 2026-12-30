---
title: "System::IO::StreamReader::Read método"
linktitle: "Leer"
second_title: "Aspose.Font para C++"
description: "Método System::IO::StreamReader::Read. Lee un solo carácter del flujo en C++."
type: docs
weight: 900
url: /es/cpp/system.io/streamreader/read/
---
## StreamReader::Read() method


Lee un solo carácter del flujo.

```cpp
virtual int System::IO::StreamReader::Read() override
```


### ReturnValue

Lee un carácter codificado con codificación UTF-16; si el carácter leído está representado por dos puntos de código en la codificación UTF-16, solo se devuelve el surragate alto.

## Ver también

* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
## StreamReader::Read(ArrayPtr\<char_t\>, int, int) method


Lee la cantidad especificada de caracteres del flujo, los convierte a codificación UTF-16 y escribe los caracteres UTF-16 resultantes en la matriz de caracteres especificada, comenzando en la posición indicada.

```cpp
virtual int System::IO::StreamReader::Read(ArrayPtr<char_t> buffer, int index, int count) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| búfer | ArrayPtr\<char_t\> | La matriz de caracteres UTF-16 a la que se escribirán los caracteres leídos del flujo |
| índice | int | Un índice basado en 0 en **buffer** en el que comenzar a escribir |
| conteo | int | El número de caracteres a leer del flujo |

### ReturnValue

El número de caracteres leídos del flujo

## Ver también

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [StreamReader](../)
* Namespace [System::IO](../../)
* Library [Aspose.Font for C++](../../../)
