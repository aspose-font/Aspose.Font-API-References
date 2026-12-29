---
title: "System::Security::Cryptography::AsymmetricSignatureDeformatter classe"
linktitle: "AsymmetricSignatureDeformatter"
second_title: "Aspose.Font per C++"
description: "System::Security::Cryptography::AsymmetricSignatureDeformatter class. Classe base per i deformatter di firme asimmetriche. Gli oggetti di questa classe devono essere allocati solo usando la funzione System::MakeObject() function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into System::SmartPtr pointer and use this pointer to pass it to functions as argument in C++."
type: docs
weight: 300
url: /it/cpp/system.security.cryptography/asymmetricsignaturedeformatter/
---
## AsymmetricSignatureDeformatter class


Classe base per i deformatter di firme asimmetriche. Gli oggetti di questa classe devono essere allocati solo usando la funzione [System::MakeObject()](../../system/makeobject/) function. Never create instance of this type on stack or using operator new, as it will result in runtime errors and/or assertion faults. Always wrap this class into [System::SmartPtr](../../system/smartptr/) pointer and use this pointer to pass it to functions as argument.

```cpp
class AsymmetricSignatureDeformatter : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| virtual [SetHashAlgorithm](./sethashalgorithm/)(System::String) | Informazioni RTTI. |
| virtual [SetKey](./setkey/)(System::SharedPtr\<AsymmetricAlgorithm\>) | Imposta la chiave da utilizzare con l'algoritmo. |
| virtual [VerifySignature](./verifysignature/)(System::ArrayPtr\<uint8_t\>, System::ArrayPtr\<uint8_t\>) | Verifica la firma sui dati. |
| virtual [VerifySignature](./verifysignature/)(System::SharedPtr\<HashAlgorithm\>, System::ArrayPtr\<uint8_t\>) | Verifica la firma sui dati. Not implemented. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
