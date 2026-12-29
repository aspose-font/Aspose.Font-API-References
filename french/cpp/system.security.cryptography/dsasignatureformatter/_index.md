---
title: "System::Security::Cryptography::DSASignatureFormatter class"
linktitle: "DSASignatureFormatter"
second_title: "Aspose.Font pour C++"
description: "Classe System::Security::Cryptography::DSASignatureFormatter. Utilisée pour créer une signature DSA. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject(). Ne créez jamais d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur System::SmartPtr et utilisez ce pointeur pour la transmettre aux fonctions en tant qu'argument en C++."
type: docs
weight: 1200
url: /fr/cpp/system.security.cryptography/dsasignatureformatter/
---
## DSASignatureFormatter class


Utilisée pour créer une signature [DSA](../dsa/). Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/). Ne créez jamais d'instance de ce type sur la pile ou avec l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur [System::SmartPtr](../../system/smartptr/) et utilisez ce pointeur pour la transmettre aux fonctions en tant qu'argument.

```cpp
class DSASignatureFormatter : public System::Security::Cryptography::AsymmetricSignatureFormatter
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [CreateSignature](./createsignature/)(ArrayPtr\<uint8_t\>) override | Crée la signature [DSA](../dsa/) pour le hachage spécifié. |
| [DSASignatureFormatter](./dsasignatureformatter/)() | Constructeur. |
| [DSASignatureFormatter](./dsasignatureformatter/)(const SharedPtr\<AsymmetricAlgorithm\>\&) | Constructeur. |
| [SetHashAlgorithm](./sethashalgorithm/)(String) override | Définit l'algorithme de hachage à utiliser. |
| [SetKey](./setkey/)(SharedPtr\<AsymmetricAlgorithm\>) override | Définit la clé à utiliser pour la signature. |
## Voir aussi

* Class [AsymmetricSignatureFormatter](../asymmetricsignatureformatter/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
