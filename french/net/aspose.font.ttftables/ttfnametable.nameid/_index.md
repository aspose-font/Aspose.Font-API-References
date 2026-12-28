---
title: "Énum TtfNameTable.NameId"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Énum Aspose.Font.TtfTables.TtfNameTableNameId. Représente NameId."
type: docs
weight: 1270
url: /fr/net/aspose.font.ttftables/ttfnametable.nameid/
---
## TtfNameTable.NameId enumeration

Représente le NameId.

```csharp
public enum NameId : ushort
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
| CopyrightNotice | `0` | 0 Avis de droit d'auteur. |
| FontFamily | `1` | 1 Famille de police. Cette chaîne est le nom de la famille de police que l'utilisateur voit sur les plateformes Macintosh. |
| FontSubfamily | `2` | 2 Sous-famille de police. Cette chaîne est la famille de police que l'utilisateur voit sur les plateformes Macintosh. |
| UniqueFontId | `3` | 3 Identification unique de sous-famille (spécification Apple). 3 Identifiant unique de police (spécification MS). |
| FullName | `4` | 4 Nom complet de la police. |
| Version | `5` | 5 Version de la table des noms. |
| PostScriptName | `6` | 6 Nom PostScript de la police. Remarque : une police ne peut avoir qu'un seul nom PostScript et ce nom doit être en ASCII. |
| TrademarkNotice | `7` | 7 Avis de marque déposée. |
| ManufacturerName | `8` | 8 Nom du fabricant. |
| DesignerName | `9` | 9 Designer ; nom du créateur de la police. |
| Description | `10` | 10 Description ; description de la police. Peut contenir des informations de révision, des recommandations d'utilisation, l'historique, les fonctionnalités, etc. |
| UrlVendor | `11` | 11 URL du fournisseur de la police (avec protocole, par ex., http://, ftp://). Si un numéro de série unique est intégré dans l'URL, il peut être utilisé pour enregistrer la police. |
| UrlDesigner | `12` | 12 URL du créateur de la police (avec protocole, par ex., http://, ftp://). |
| LicenseDescription | `13` | 13 Description de la licence ; description de la manière dont la police peut être utilisée légalement, ou différents scénarios d'exemple d'utilisation sous licence. Ce champ doit être rédigé en langage clair, pas en jargon juridique. |
| LicenseInfoUrl | `14` | 14 URL des informations de licence, où des informations supplémentaires sur la licence peuvent être trouvées. |
| PreferredFamily | `16` | 15 Réservé 16 Preferred Family (Windows uniquement) ; sous Windows, le nom de la Family est affiché dans le menu de la Font ; le nom de la Subfamily est présenté comme le nom du Style. Pour des raisons historiques, les familles de Font contenaient au maximum quatre styles, mais les concepteurs de Font peuvent regrouper plus de quatre polices dans une même famille. Les ID Preferred Family et Preferred Subfamily permettent aux concepteurs de Font d'inclure les groupements de family/subfamily préférés. Ces ID ne sont présents que s'ils diffèrent des ID 1 et 2. |
| PreferredSubfamily | `17` | 17 Preferred Subfamily (Windows uniquement) ; sous Windows, le nom de la Family est affiché dans le menu de la Font ; le nom de la Subfamily est présenté comme le nom du Style. Pour des raisons historiques, les familles de Font contenaient au maximum quatre styles, mais les concepteurs de Font peuvent regrouper plus de quatre polices dans une même famille. Les ID Preferred Family et Preferred Subfamily permettent aux concepteurs de Font d'inclure les groupements de family/subfamily préférés. Ces ID ne sont présents que s'ils diffèrent des ID 1 et 2. |
| CompatibleFull | `18` | 18 Compatible Full (Macintosh uniquement) ; sur le Macintosh, le nom du menu est construit à l'aide de la ressource Font. Cela correspond généralement au Full Name. Si vous souhaitez que le nom de la Font apparaisse différemment du Full Name, vous pouvez insérer le Compatible Full Name dans l'ID 18. Ce nom n'est pas utilisé par le système Mac OS lui‑même, mais peut être utilisé par les développeurs d'applications (par ex., Adobe). |
| SampleText | `19` | 19 Texte d'exemple. Cela peut être le nom de la Font, ou tout autre texte que le concepteur estime être le meilleur exemple pour montrer à quoi ressemble la Font. |
| PostScriptCID | `20` | Sa présence dans une police signifie que le nameID 6 contient un nom de police PostScript destiné à être utilisé avec l’invocation « composefont » afin d’appeler la police dans un interpréteur PostScript. |
| WwsFamilyName | `21` | Utilisé pour fournir un nom de famille conforme au modèle WWS au cas où les entrées des ID 16 et 17 ne respecteraient pas le modèle WWS. |
| WwsSubfamilyName | `22` | Utilisé conjointement avec l'ID 21, cet ID fournit un nom de sous‑famille conforme au modèle WWS (reflétant uniquement les attributs de poids, de largeur et d’inclinaison) au cas où les entrées des ID 16 et 17 ne respecteraient pas le modèle WWS. |
| LightBackground | `23` | Cet ID, s'il est utilisé dans le tableau Palette Labels du tableau CPAL, indique que la palette de couleurs correspondante dans le tableau CPAL est appropriée pour être utilisée avec la police lors de son affichage sur un fond clair comme le blanc. |
| DarkBackground | `24` | Cet ID, s'il est utilisé dans le tableau Palette Labels du tableau CPAL, indique que la palette de couleurs correspondante dans le tableau CPAL est appropriée pour être utilisée avec la police lors de son affichage sur un fond sombre comme le noir. |
| VariationsPostScriptNamePrefix | `25` | Si présent dans une police variable, il peut être utilisé comme préfixe de famille dans l'algorithme de génération de nom PostScript pour les polices à variation. |

### Voir aussi

* class [TtfNameTable](../ttfnametable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


