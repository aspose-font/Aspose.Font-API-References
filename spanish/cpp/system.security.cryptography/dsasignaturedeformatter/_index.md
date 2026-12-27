---
title: "Clase System::Security::Cryptography::DSASignatureDeformatter"
linktitle: "DSASignatureDeformatter"
second_title: "Aspose.Font para C++"
description: "Clase System::Security::Cryptography::DSASignatureDeformatter. Utilizada para verificar las firmas DSA. Los objetos de esta clase solo deben asignarse mediante la función System::MakeObject(). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use ese puntero para pasarlo a funciones como argumento en C++."
type: docs
weight: 1100
url: /es/cpp/system.security.cryptography/dsasignaturedeformatter/
---
## DSASignatureDeformatter class


Utilizada para verificar las firmas [DSA](../dsa/). Los objetos de esta clase solo deben asignarse mediante la función [System::MakeObject()](../../system/makeobject/). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores en tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use ese puntero para pasarlo a funciones como argumento.

```cpp
class DSASignatureDeformatter : public System::Security::Cryptography::AsymmetricSignatureDeformatter
```

## Métodos

| Método | Descripción |
| --- | --- |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)() | Constructor. |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | Constructor. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | Establece el algoritmo hash a usar. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | Establece la clave a usar para la verificación. |
| [VerifySignature](./verifysignature/)(ArrayPtr\<uint8_t\>, ArrayPtr\<uint8_t\>) override | Verifica la firma [DSA](../dsa/) del hash especificado. |
## Ver también

* Class [AsymmetricSignatureDeformatter](../asymmetricsignaturedeformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
