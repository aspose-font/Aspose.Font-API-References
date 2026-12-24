---
title: "System::Security::Cryptography::DSASignatureDeformatter classe"
linktitle: "DSASignatureDeformatter"
second_title: "Aspose.Font pour C++"
description: "System::Security::Cryptography::DSASignatureDeformatter classe. Utilisé pour vérifier les signatures DSA. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject(). Ne créez jamais d'instance de ce type sur la pile ou en utilisant l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur System::SmartPtr et utilisez ce pointeur pour le transmettre aux fonctions en argument en C++."
type: docs
weight: 1100
url: /fr/cpp/system.security.cryptography/dsasignaturedeformatter/
---
## DSASignatureDeformatter class


Utilisé pour vérifier les signatures [DSA](../dsa/). Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/). Ne créez jamais d'instance de ce type sur la pile ou en utilisant l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur [System::SmartPtr](../../system/smartptr/) et utilisez ce pointeur pour le transmettre aux fonctions en argument.

```cpp
class DSASignatureDeformatter : public System::Security::Cryptography::AsymmetricSignatureDeformatter
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)() | Constructeur. |
| [DSASignatureDeformatter](./dsasignaturedeformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | Constructeur. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | Définit l'algorithme de hachage à utiliser. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | Définit la clé à utiliser pour la vérification. |
| [VerifySignature](./verifysignature/)(ArrayPtr\<uint8_t\>, ArrayPtr\<uint8_t\>) override | Vérifie la signature [DSA](../dsa/) du hachage spécifié. |
## Voir aussi

* Class [AsymmetricSignatureDeformatter](../asymmetricsignaturedeformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
