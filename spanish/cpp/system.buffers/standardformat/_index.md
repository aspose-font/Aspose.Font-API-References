---
title: "System::Buffers::StandardFormat clase"
linktitle: "StandardFormat"
second_title: "Aspose.Font para C++"
description: "System::Buffers::StandardFormat clase. Representa un especificador de formato estándar con una precisión opcional. Envuelve un símbolo de formato (un solo carácter, p. ej. ''D'', ''X'', ''O'' o ''\\\\0'' para el formato predeterminado) y una precisión opcional en el rango [0, 99]. Este tipo debe asignarse en la pila y pasarse a funciones por valor o por referencia. Nunca use la clase System::SmartPtr para gestionar objetos de este tipo en C++."
type: docs
weight: 1000
url: /es/cpp/system.buffers/standardformat/
---
## StandardFormat class


Representa un especificador de formato estándar con una precisión opcional. Envuelve un símbolo de formato (un solo carácter, p. ej. 'D', 'X', 'O' o '\\0' para el formato predeterminado) y una precisión opcional en el rango [0, 99]. Este tipo debe asignarse en la pila y pasarse a funciones por valor o por referencia. Nunca use la clase [System::SmartPtr](../../system/smartptr/) para gestionar objetos de este tipo.

```cpp
class StandardFormat : public System::Details::BoxableObjectBase
```

## Métodos

| Método | Descripción |
| --- | --- |
| [Equals](./equals/)(const StandardFormat\&) const | Determina si la instancia actual es igual a la especificada. |
| [get_Format](./get_format/)() const | Obtiene el símbolo de formato estándar. |
| [get_IsDefault](./get_isdefault/)() const | Determina si esta instancia representa el formato predeterminado. |
| [get_Precision](./get_precision/)() const | Obtiene la precisión (número de dígitos) para este formato, o NoPrecision si no hay ninguna. |
| [GetHashCode](./gethashcode/)() const | Devuelve un código hash para el [StandardFormat](./) actual. |
| [StandardFormat](./standardformat/)() | Construye un [StandardFormat](./) predeterminado que representa el formato predeterminado. |
| explicit [StandardFormat](./standardformat/)(char_t) | Construye un [StandardFormat](./) con el símbolo de formato especificado y sin precisión. |
| [StandardFormat](./standardformat/)(char_t, uint8_t) | Construye un [StandardFormat](./) con el símbolo de formato especificado y precisión. |
| [ToString](./tostring/)() const | Devuelve una representación en cadena del [StandardFormat](./) actual. Las instancias de formato predeterminado se representan como "default"; de lo contrario, la representación es el símbolo de formato opcionalmente seguido de la precisión, p. ej. "X", "X4", "O". |
## Campos

| Campo | Descripción |
| --- | --- |
| static constexpr [DefaultFormatSymbol](./defaultformatsymbol/) | El símbolo usado para representar el formato predeterminado. Una instancia cuyo Formato sea igual a este valor (y cuya Precisión sea NoPrecision) se considera predeterminada. |
| static constexpr [NoPrecision](./noprecision/) | El valor máximo de precisión que se puede especificar. Una precisión de este valor significa "sin precisión explícita". |
## Ver también

* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
