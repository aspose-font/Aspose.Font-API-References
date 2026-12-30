---
title: "Classe TtfNameTable"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.TtfTables.TtfNameTable. Représente la table des noms du fichier de police TTF."
type: docs
weight: 1220
url: /fr/net/aspose.font.ttftables/ttfnametable/
---
## TtfNameTable class

Représente la table \"name\" du fichier de police TTF.

```csharp
public class TtfNameTable : TtfTableBase
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Offset](../../aspose.font.ttftables/ttftablebase/offset/) { get; } | Obtient le décalage depuis le début du sfnt. |
| [TtfTables](../../aspose.font.ttftables/ttftablebase/ttftables/) { get; } | Référence au référentiel de tables TTF. |
| static [Tag](../../aspose.font.ttftables/ttfnametable/tag/) { get; } | Obtient le tag de la table. |

## Méthodes

| Nom | Description |
| --- | --- |
| [AddMultiLanguageNames](../../aspose.font.ttftables/ttfnametable/addmultilanguagenames/)(MultiLanguageString, PlatformId, ushort, NameId) | Extrait toutes les chaînes multilingues de l'objet *mlNames* passé et crée la structure NameRecord correspondante pour chaque chaîne extraite en utilisant les paramètres passés *platformId*, *platformSpecificId* et *nameId*. La valeur du champ languageID est extraite de l'objet *mlNames*. Le nouveau enregistrement créé est ajouté à la table. Si un enregistrement qui coïncide avec le nouvellement créé par les champs platformID, platformSpecificID, nameID et languageId est trouvé, alors le nouvel enregistrement ne sera pas ajouté et seules les données de chaîne seront mises à jour pour l'enregistrement existant. |
| [AddName](../../aspose.font.ttftables/ttfnametable/addname/)(NameId, PlatformId, int, int, string) | Ajoute une entrée dans la table. La catégorie de données de chaîne à ajouter est spécifiée par le paramètre *name*. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords)(PlatformId, ushort) | Supprime tous les enregistrements liés à la plateforme spécifiée. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_1)(PlatformId, ushort, NameId) | Supprime tous les enregistrements liés aux paramètres passés. |
| [DeleteRecords](../../aspose.font.ttftables/ttfnametable/deleterecords/#deleterecords_2)(PlatformId, ushort, NameId, ushort) | Supprime le(s) enregistrement(s) lié(s) aux paramètres spécifiés. |
| [DeleteRecordsByNameId](../../aspose.font.ttftables/ttfnametable/deleterecordsbynameid/)(NameId) | Supprime tous les enregistrements liés au paramètre nameId passé. |
| [GetAllNameRecords](../../aspose.font.ttftables/ttfnametable/getallnamerecords/)() | Renvoie toutes les structures [`NameRecord`](../ttfnametable.namerecord/) de la table. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid)(NameId) | Renvoie un nom par nameId. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_1)(NameId, PlatformId) | Renvoie un nom par nameId en utilisant l'identifiant de plateforme passé. |
| [GetMultiLanguageNameById](../../aspose.font.ttftables/ttfnametable/getmultilanguagenamebyid/#getmultilanguagenamebyid_2)(NameId, PlatformId, ushort) | Renvoie un nom sous forme d'objet du type [`MultiLanguageString`](../../aspose.font/multilanguagestring/). La méthode collecte toutes les structures NameRecord qui coïncident avec les paramètres passés nameId, platformId et platformSpecificId, puis construit l'objet résultant à partir de cette liste de structures. |
| [GetNameById](../../aspose.font.ttftables/ttfnametable/getnamebyid/)(NameId) | Renvoie un nom par nameId s'il est trouvé, sinon null. |
| [GetNameRecordsByNameId](../../aspose.font.ttftables/ttfnametable/getnamerecordsbynameid/)(NameId) | Renvoie toutes les structures [`NameRecord`](../ttfnametable.namerecord/) dont le champ NameId est égal à la valeur *nameId* passée. Si aucun enregistrement n'est trouvé, un tableau vide sera renvoyé. |
| [UpdateName](../../aspose.font.ttftables/ttfnametable/updatename/)(PlatformId, ushort, NameId, ushort, string) | Met à jour le nom dans le(s) enregistrement(s) lié(s) à la plateforme spécifiée (combinaison de platformId et platformSpecificId), à la catégorie (nameId) et à la langue (languageId). |
| [UpdateNamesByNameId](../../aspose.font.ttftables/ttfnametable/updatenamesbynameid/)(NameId, string) | Sélectionne tous les enregistrements liés à la catégorie logique de chaîne, spécifiée par le paramètre *nameId*, et met à jour le champ nom (données de chaîne) dans ces enregistrements. Les champs liés à la plateforme (platformID, Platform-specific encoding ID) et à la langue (Language ID) ne sont pas affectés par cette méthode. Seules les données de chaîne du nom sont remplacées par un nouveau nom. Utilisez cette méthode avec prudence, car elle remplacera les noms originaux pour toutes les plateformes et langues liées à *nameId*. Elle peut créer des conflits dans les cas où les noms originaux avaient des valeurs différentes, car l'opération de remplacement change toutes ces valeurs par une seule nouvelle. Et cette nouvelle valeur peut présenter une incohérence logique avec certaines plateformes et langues. Cette méthode est utile dans les cas où le nom original a une représentation unique pour toutes les plateformes et langues, par exemple lorsque les données de chaîne du nom sont en anglais. |

## Autres membres

| Nom | Description |
| --- | --- |
| enum [MacLanguageId](../../aspose.font.ttftables/ttfnametable.maclanguageid) | Énumération des identifiants de langue de la plateforme Macintosh. |
| enum [MacPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.macplatformspecificid) | Représente l'énumération PlatformSpecificId de la plateforme Macintosh. |
| enum [MSLanguageId](../../aspose.font.ttftables/ttfnametable.mslanguageid) | Énumération des identifiants de langue de la plateforme Microsoft. |
| enum [MSPlatformSpecificId](../../aspose.font.ttftables/ttfnametable.msplatformspecificid) | Représente l'énumération PlatformSpecificId de la plateforme Microsoft. |
| enum [NameId](../../aspose.font.ttftables/ttfnametable.nameid) | Représente le NameId. |
| class [NameRecord](../../aspose.font.ttftables/ttfnametable.namerecord) | Représente la structure NameRecord de la table 'name' |
| enum [PlatformId](../../aspose.font.ttftables/ttfnametable.platformid) | Représente l'énumération PlatformId. |
| enum [UnicodePlatformSpecificId](../../aspose.font.ttftables/ttfnametable.unicodeplatformspecificid) | Représente l'énumération unicode spécifique à la plateforme. |

### Voir aussi

* class [TtfTableBase](../ttftablebase/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


