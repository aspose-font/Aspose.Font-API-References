---
title: "System::Security::Cryptography::DSASignatureFormatter class"
linktitle: "DSASignatureFormatter"
second_title: "Aspose.Font para C++"
description: "Clase System::Security::Cryptography::DSASignatureFormatter. Se utiliza para crear una firma DSA. Los objetos de esta clase solo deben asignarse mediante la función System::MakeObject() . Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero System::SmartPtr y use ese puntero para pasarla a funciones como argumento en C++."
type: docs
weight: 1200
url: /es/cpp/system.security.cryptography/dsasignatureformatter/
---
## DSASignatureFormatter class


Se utiliza para crear una firma [DSA](../dsa/). Los objetos de esta clase solo deben asignarse mediante la función [System::MakeObject()](../../system/makeobject/). Nunca cree una instancia de este tipo en la pila ni usando el operador new, ya que provocará errores de tiempo de ejecución y/o fallas de aserción. Siempre envuelva esta clase en un puntero [System::SmartPtr](../../system/smartptr/) y use ese puntero para pasarla a funciones como argumento.

```cpp
class DSASignatureFormatter : public System::Security::Cryptography::AsymmetricSignatureFormatter
```

## Métodos

| Método | Descripción |
| --- | --- |
| [CreateSignature](./createsignature/)(ArrayPtr\<uint8_t\>) override | Crea la firma [DSA](../dsa/) para el hash especificado. |
| [DSASignatureFormatter](./dsasignatureformatter/)() | Constructor. |
| [DSASignatureFormatter](./dsasignatureformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | Constructor. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | Establece el algoritmo hash a usar. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | Establece la clave a usar para la firma. |
## Ver también

* Class [AsymmetricSignatureFormatter](../asymmetricsignatureformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
