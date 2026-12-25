---
title: "System::Security::Cryptography::DSASignatureDeformatter classe"
linktitle: "DSASignatureDeformatter"
second_title: "Aspose.Font per C++"
description: "System::Security::Cryptography::DSASignatureDeformatter classe. Utilizzato per verificare le firme DSA. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e utilizza tale puntatore per passarla alle funzioni come argomento in C++."
type: docs
weight: 1100
url: /it/cpp/system.security.cryptography/dsasignaturedeformatter/
---
## DSASignatureDeformatter class


Utilizzato per verificare le firme [DSA](../dsa/). Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizza tale puntatore per passarla alle funzioni come argomento.

```cpp
class DSASignatureDeformatter : public System::Security::Cryptography::AsymmetricSignatureDeformatter
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)() | Costruttore. |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | Costruttore. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | Imposta l'algoritmo hash da utilizzare. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | Imposta la chiave da usare per la verifica. |
| [VerifySignature](./verifysignature/)(ArrayPtr\<uint8_t\>, ArrayPtr\<uint8_t\>) override | Verifica la firma [DSA](../dsa/) dell'hash specificato. |
## Vedi anche

* Class [AsymmetricSignatureDeformatter](../asymmetricsignaturedeformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
