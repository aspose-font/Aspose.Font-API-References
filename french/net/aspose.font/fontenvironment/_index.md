---
title: "Classe FontEnvironment"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Aspose.Font.FontEnvironment classe. Fournit des informations sur l'environnement et la plateforme actuels."
type: docs
weight: 330
url: /fr/net/aspose.font/fontenvironment/
---
## FontEnvironment class

Fournit des informations sur l’environnement et la plateforme actuels.

```csharp
public class FontEnvironment
```

## Propriétés

| Nom | Description |
| --- | --- |
| static [Current](../../aspose.font/fontenvironment/current/) { get; } | Obtient l'environnement actuel. |
| [CurrentPlatformId](../../aspose.font/fontenvironment/currentplatformid/) { get; } | Obtient l'ID de la plateforme actuelle. |
| [FontSpecificEncodings](../../aspose.font/fontenvironment/fontspecificencodings/) { get; } | Stocke des encodages spécifiques pour les polices sensibles aux consommateurs. Par exemple, les documents PDF utilisent les encodages spécifiques Adobe Symbol et ZapfDingbats. |
| [Strictness](../../aspose.font/fontenvironment/strictness/) { get; set; } | Certaines polices peuvent contenir des données inattendues, des fonctionnalités non spécifiées, ou être grossièrement tronquées. Un réglage tolérant est recommandé pour les consommateurs qui souhaitent ouvrir n'importe quelle police, quelle que soit son éventuelle inadéquation. Les structures internes des polices ne sont pas garanties d'être cohérentes. Un réglage strict est recommandé pour les consommateurs qui souhaitent ouvrir principalement des polices valides et solides. |
| static [CffCommonFontsSettings](../../aspose.font/fontenvironment/cffcommonfontssettings/) { get; } | Paramètres communs aux polices CFF. |

### Voir aussi

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


