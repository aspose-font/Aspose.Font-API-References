---
title: "classe System::Security::Cryptography::DSASignatureFormatter"
linktitle: "DSASignatureFormatter"
second_title: "Aspose.Font per C++"
description: "Classe System::Security::Cryptography::DSASignatureFormatter. Utilizzata per creare una firma DSA. Gli oggetti di questa classe devono essere allocati solo tramite la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgere sempre questa classe in un puntatore System::SmartPtr e utilizzare tale puntatore per passarla alle funzioni come argomento in C++."
type: docs
weight: 1200
url: /it/cpp/system.security.cryptography/dsasignatureformatter/
---
## DSASignatureFormatter class


Utilizzata per creare una firma [DSA](../dsa/). Gli oggetti di questa classe devono essere allocati solo tramite la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgere sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e utilizzare tale puntatore per passarla alle funzioni come argomento.

```cpp
class DSASignatureFormatter : public System::Security::Cryptography::AsymmetricSignatureFormatter
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [CreateSignature](./createsignature/)(ArrayPtr\<uint8_t\>) override | Crea la firma [DSA](../dsa/) per l'hash specificato. |
| [DSASignatureFormatter](./dsasignatureformatter/)() | Costruttore. |
| [DSASignatureFormatter](./dsasignatureformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | Costruttore. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | Imposta l'algoritmo hash da utilizzare. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | Imposta la chiave da utilizzare per la firma. |
## Vedi anche

* Class [AsymmetricSignatureFormatter](../asymmetricsignatureformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
