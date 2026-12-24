---
title: "System::Net::Security::EncryptionPolicy enum"
linktitle: "EncryptionPolicy"
second_title: "Aspose.Font pour C++"
description: "System::Net::Security::EncryptionPolicy enum. Énumère les politiques de chiffrement en C++."
type: docs
weight: 400
url: /fr/cpp/system.net.security/encryptionpolicy/
---
## EncryptionPolicy enum


Énumère les politiques de chiffrement.

```cpp
enum class EncryptionPolicy
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| RequireEncryption | 0 | Exige le chiffrement et n’autorise jamais un chiffre 'Null'. |
| AllowNoEncryption | 1 | Préfère utiliser le chiffrement complet mais un chiffre 'Null' peut être utilisé si le serveur accepte. |
| NoEncryption | 2 | Autorise l’absence de chiffrement et demande qu’un chiffre 'Null' soit utilisé si l’autre extrémité peut gérer un chiffre 'Null'. |

## Voir aussi

* Namespace [System::Net::Security](../)
* Library [Aspose.Font for C++](../../)
