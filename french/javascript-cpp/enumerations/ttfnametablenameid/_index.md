---
title: "Enum TtfNameTableNameId"
second_title: "Aspose.Font pour JavaScript via C++"
description: "Aspose.Font.TtfNameTableNameId enum. Spécifie NameId"
type: docs
weight: 120
url: /fr/javascript-cpp/enumerations/ttfnametablenameid/
---
## TtfNameTableNameId enumeration

Spécifie le NameId.

```csharp
 enum TtfNameTableNameId
```

### Valeurs

| Nom | Valeur | Description |
| --- | --- | --- |
|  | CopyrightNotice | `0` | Avis de droit d'auteur. |
|  | FontFamily | `1` | Famille de police. Cette chaîne est le nom de la famille de police que l'utilisateur voit sur les plateformes Macintosh. |
|  | FontSubfamily | `2` | Sous-famille de police. Cette chaîne est la famille de police que l'utilisateur voit sur les plateformes Macintosh. |
|  | UniqueFontId | `3` | Identification unique de sous-famille (spécification Apple). 3 Identifiant unique de police (spécification MS). |
|  | FullName | `4` | Nom complet de la police. |
|  | Version | `5` | Version de la table des noms. |
|  | PostScriptName | `6` | Nom PostScript de la police. Remarque : une police ne peut avoir qu'un seul nom PostScript et ce nom doit être en ASCII. |
|  | TrademarkNotice | `7` | Avis de marque déposée. |
|  | ManufacturerName | `8` | Nom du fabricant. |
|  | DesignerName | `9` | Concepteur ; nom du concepteur de la police. |
|  | Description | `10` | Description ; description de la police. Peut contenir des informations de révision, des recommandations d’utilisation, l’historique, des caractéristiques, etc. |
|  | UrlVendor | `11` | URL du fournisseur de la police (avec protocole, par ex., http://, ftp://). Si un numéro de série unique est intégré dans l’URL, il peut être utilisé pour enregistrer la police. |
|  | UrlDesigner | `12` | URL du concepteur de la police (avec protocole, par ex., http://, ftp://) |
|  | LicenseDescription | `13` | Description de la licence ; description de la façon dont la police peut être utilisée légalement, ou différents scénarios d’exemple d’utilisation sous licence. Ce champ doit être rédigé en langage clair, pas en jargon juridique. |
|  | LicenseInfoUrl | `14` | URL des informations de licence, où des informations supplémentaires sur la licence peuvent être trouvées. |
|  | PreferredFamily | `16` | `15` Réservé `16` Famille préférée (Windows uniquement) ; sous Windows, le nom de la Famille est affiché dans le menu de la police ; le nom de la Sous-famille est présenté comme le nom du Style. Pour des raisons historiques, les familles de polices contenaient un maximum de quatre styles, mais les concepteurs de polices peuvent regrouper plus de quatre polices dans une même famille. Les ID de Famille préférée et de Sous-famille préférée permettent aux concepteurs de polices d’inclure les groupements de famille/sous-famille préférés. Ces ID ne sont présents que s’ils diffèrent des ID 1 et 2. |
|  | PreferredSubfamily | `17` | Sous-famille préférée (Windows uniquement) ; sous Windows, le nom de la Famille est affiché dans le menu de la police ; le nom de la Sous-famille est présenté comme le nom du Style. Pour des raisons historiques, les familles de polices contenaient un maximum de quatre styles, mais les concepteurs de polices peuvent regrouper plus de quatre polices dans une même famille. Les ID de Famille préférée et de Sous-famille préférée permettent aux concepteurs de polices d’inclure les groupements de famille/sous-famille préférés. Ces ID ne sont présents que s’ils diffèrent des ID 1 et 2. |
|  | CompatibleFull | `18` | Nom complet compatible (Macintosh uniquement) ; sur Macintosh, le nom du menu est construit à l’aide de la ressource de police. Cela correspond généralement au Nom complet. Si vous souhaitez que le nom de la police apparaisse différemment du Nom complet, vous pouvez insérer le Nom complet compatible dans l’ID 18. Ce nom n’est pas utilisé par le système Mac OS lui‑même, mais peut être utilisé par les développeurs d’applications (par ex., Adobe). |
|  | SampleText | `19` | Texte d’exemple. Cela peut être le nom de la police, ou tout autre texte que le concepteur estime être le meilleur exemple pour montrer à quoi ressemble la police. |
|  | PostScriptCID | `20` | Sa présence dans une police signifie que le nameID 6 contient un nom de police PostScript destiné à être utilisé avec l’invocation "composefont" afin d’appeler la police dans un interpréteur PostScript. |
|  | WwsFamilyName | `21` | Utilisé pour fournir un nom de famille conforme au modèle WWS au cas où les entrées des ID 16 et 17 ne respecteraient pas le modèle WWS. |
|  | WwsSubfamilyName | `22` | Utilisé conjointement avec l’ID 21, cet ID fournit un nom de sous‑famille conforme au modèle WWS (reflétant uniquement les attributs de poids, de largeur et d’inclinaison) au cas où les entrées des ID 16 et 17 ne respecteraient pas le modèle WWS. |
|  | LightBackground | `23` | Cet ID, s’il est utilisé dans le tableau Palette Labels du CPAL, indique que la palette de couleurs correspondante dans le tableau CPAL est appropriée pour être utilisée avec la police lorsqu’elle est affichée sur un fond clair comme le blanc. |
|  | DarkBackground | `24` | Cet ID, s’il est utilisé dans le tableau Palette Labels du CPAL, indique que la palette de couleurs correspondante dans le tableau CPAL est appropriée pour être utilisée avec la police lorsqu’elle est affichée sur un fond sombre comme le noir. |
|  | VariationsPostScriptNamePrefix | `25` | S’il est présent dans une police variable, il peut être utilisé comme préfixe de famille dans l’algorithme de génération de nom PostScript pour les polices à variations. |

