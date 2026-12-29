---
title: "System::Security::Cryptography::RijndaelManaged classe"
linktitle: "RijndaelManaged"
second_title: "Aspose.Font pour C++"
description: "System::Security::Cryptography::RijndaelManaged classe. Algorithme Rijndael géré. Prend en charge uniquement les modes ECB et CFB avec remplissage None et le mode CBC avec remplissages None et Zeros. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction System::MakeObject(). Ne créez jamais d'instance de ce type sur la pile ou en utilisant l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur System::SmartPtr et utilisez ce pointeur pour le transmettre aux fonctions en argument en C++."
type: docs
weight: 3100
url: /fr/cpp/system.security.cryptography/rijndaelmanaged/
---
## RijndaelManaged class


Algorithme [Rijndael](../rijndael/) géré. Prend en charge uniquement les modes ECB et CFB avec remplissage None et le mode CBC avec remplissages None et Zeros. Les objets de cette classe ne doivent être alloués qu'en utilisant la fonction [System::MakeObject()](../../system/makeobject/). Ne créez jamais d'instance de ce type sur la pile ou en utilisant l'opérateur new, car cela entraînera des erreurs d'exécution et/ou des échecs d'assertion. Enveloppez toujours cette classe dans un pointeur [System::SmartPtr](../../system/smartptr/) et utilisez ce pointeur pour le transmettre aux fonctions en argument.

```cpp
class RijndaelManaged : public System::Security::Cryptography::Rijndael
```

## Méthodes

| Méthode | Description |
| --- | --- |
| [CreateDecryptor](./createdecryptor/)(System::ArrayPtr\<uint8_t\>, System::ArrayPtr\<uint8_t\>) override | Crée un objet décryptor avec des paramètres explicites. |
| virtual [CreateDecryptor](./createdecryptor/)() | Crée un objet décryptor avec des paramètres définis par l'objet algorithme. |
| [CreateEncryptor](./createencryptor/)(System::ArrayPtr\<uint8_t\>, System::ArrayPtr\<uint8_t\>) override | Crée un objet encryptor avec des paramètres explicites. |
| virtual [CreateEncryptor](./createencryptor/)() | Crée un objet encryptor avec des paramètres définis par l'objet algorithme. |
| [GenerateIV](./generateiv/)() override | Crée une valeur initiale aléatoire et la stocke dans les internes de l'algorithme. |
| [GenerateKey](./generatekey/)() override | Crée une clé aléatoire et la stocke dans les données internes de l'algorithme. |
## Voir aussi

* Class [Rijndael](../rijndael/)
* Namespace [System::Security::Cryptography](../)
* Library [Aspose.Font for C++](../../)
