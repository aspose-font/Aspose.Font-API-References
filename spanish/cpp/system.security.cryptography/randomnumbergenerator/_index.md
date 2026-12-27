---
title: "Clase System::Security::Cryptography::RandomNumberGenerator"
linktitle: "RandomNumberGenerator"
second_title: "Aspose.Font para C++"
description: "Clase System::Security::Cryptography::RandomNumberGenerator. Clase abstracta para que los generadores de números aleatorios hereden de ella. Los objetos de esta clase solo deben asignarse usando la función System::MakeObject() . Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use este puntero para pasarlo a funciones como argumento en C++."
type: docs
weight: 2600
url: /es/cpp/system.security.cryptography/randomnumbergenerator/
---
## RandomNumberGenerator class


Clase abstracta para que los generadores de números aleatorios hereden de ella. Los objetos de esta clase solo deben asignarse usando la función [System::MakeObject()](../../system/makeobject/) . Nunca cree una instancia de este tipo en la pila o usando el operador new, ya que resultará en errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use este puntero para pasarlo a funciones como argumento.

```cpp
class RandomNumberGenerator : public virtual System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| static [Create](./create/)() | Crea una instancia de la implementación predeterminada de un generador de números aleatorios criptográfico que se puede usar para generar datos aleatorios. No implementado. |
| virtual [GetBytes](./getbytes/)(ArrayPtr\<uint8_t\>) | Llena los elementos existentes del arreglo con bytes aleatorios. |
| virtual [GetBytes](./getbytes/)(ArrayPtr\<uint8_t\>, int, int) | Llena la porción existente del arreglo con bytes aleatorios. |
| virtual [GetBytes](./getbytes/)(System::Details::ArrayView\<uint8_t\>) | Llena los elementos existentes de la vista del arreglo con bytes aleatorios. |
| virtual [GetBytes](./getbytes/)(System::Details::ArrayView\<uint8_t\>, int, int) | Llena la porción existente de la vista del arreglo con bytes aleatorios. |
| [GetBytes](./getbytes/)(System::Details::StackArray\<uint8_t, N\>\&) | Llena los elementos existentes del arreglo de pila con bytes aleatorios. |
| [GetBytes](./getbytes/)(System::Details::StackArray\<uint8_t, N\>\&, int, int) | Llena la porción existente del arreglo de pila con bytes aleatorios. |
| virtual [GetNonZeroBytes](./getnonzerobytes/)(ArrayPtr\<uint8_t\>) | Llena los elementos existentes del arreglo con bytes aleatorios no nulos. |
| virtual [GetNonZeroBytes](./getnonzerobytes/)(System::Details::ArrayView\<uint8_t\>) | Llena los elementos existentes de la vista del arreglo con bytes aleatorios no nulos. |
| [GetNonZeroBytes](./getnonzerobytes/)(System::Details::StackArray\<uint8_t, N\>\&) | Llena los elementos existentes del arreglo de pila con bytes aleatorios no nulos. |
## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
