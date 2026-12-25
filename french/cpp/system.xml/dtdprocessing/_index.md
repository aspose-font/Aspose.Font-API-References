---
title: "System::Xml::DtdProcessing enum"
linktitle: "DtdProcessing"
second_title: "Aspose.Font pour C++"
description: "System::Xml::DtdProcessing enum. Spécifie les options de traitement des DTD. L'énumération DtdProcessing est utilisée par la classe XmlReaderSettings en C++."
type: docs
weight: 4700
url: /fr/cpp/system.xml/dtdprocessing/
---
## DtdProcessing enum


Spécifie les options de traitement des DTD. L'énumération [DtdProcessing](./) est utilisée par la classe [XmlReaderSettings](../xmlreadersettings/).

```cpp
enum class DtdProcessing
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| Prohibit | 0 | Spécifie que lorsqu'un DTD est rencontré, une [XmlException](../xmlexception/) est levée avec un message indiquant que les DTD sont interdits. C'est le comportement par défaut. |
| Ignorer | 1 | Force l'élément DOCTYPE à être ignoré. Aucun traitement de DTD ne se produit, et le DTD/DOCTYPE est perdu en sortie. |
| Analyser | 2 | Utilisé pour l'analyse des DTD. |

## Voir aussi

* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
