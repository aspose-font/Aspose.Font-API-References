---
title: "Classe FontDefinition"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Aspose.Font.Sources.FontDefinition class. Représente la définition d'un ensemble de fichiers de police. Cette classe contient des champs qui ne sont pas liés aux données internes de la police. Ces champs décrivent le placement de la police et d'autres données nécessaires pour charger la police à partir d'une source de fichier de police, de la mémoire, etc."
type: docs
weight: 770
url: /fr/net/aspose.font.sources/fontdefinition/
---
## FontDefinition class

Représente la définition d'un ensemble de fichiers de police. Cette classe contient des champs qui ne sont pas liés aux données internes de la police. Ces champs décrivent le placement de la police et d'autres données nécessaires pour charger la police à partir d'une source de police (fichier, mémoire, etc.).

```csharp
public class FontDefinition
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [FontDefinition](fontdefinition/#constructor)(FontType, FontFileDefinition) | Crée une définition de police à fichier unique. |
| [FontDefinition](fontdefinition/#constructor_1)(FontType, FontFileDefinition[]) | Crée une définition de police à plusieurs fichiers. |
| [FontDefinition](fontdefinition/#constructor_2)(FontType, StreamSource) | Crée une définition de police à fichier unique. |
| [FontDefinition](fontdefinition/#constructor_3)(FontType, string, StreamSource) | Crée une définition de police à fichier unique. |
| [FontDefinition](fontdefinition/#constructor_6)(string, FontType, FontFileDefinition) | Crée une définition de police à fichier unique. |
| [FontDefinition](fontdefinition/#constructor_4)(MultiLanguageString, MultiLanguageString, FontType, FontFileDefinition) | Crée une définition de police à plusieurs fichiers. |
| [FontDefinition](fontdefinition/#constructor_5)(MultiLanguageString, MultiLanguageString, FontType, FontFileDefinition[]) | Crée une définition de police à plusieurs fichiers. |
| [FontDefinition](fontdefinition/#constructor_7)(string, FontType, string, StreamSource) | Crée une définition de police à fichier unique. |
| [FontDefinition](fontdefinition/#constructor_8)(string, string, FontType, FontFileDefinition) | Crée une définition de police à fichier unique. |
| [FontDefinition](fontdefinition/#constructor_9)(string, string, FontType, FontFileDefinition[]) | Crée une définition de police à plusieurs fichiers. |

## Propriétés

| Nom | Description |
| --- | --- |
| [FileDefinitions](../../aspose.font.sources/fontdefinition/filedefinitions/) { get; } | Obtient la collection des définitions de fichiers. |
| virtual [FontName](../../aspose.font.sources/fontdefinition/fontname/) { get; } | Renvoie le nom de la police. |
| virtual [FontNames](../../aspose.font.sources/fontdefinition/fontnames/) { get; } | Obtient les noms de la police sous forme de [`MultiLanguageString`](../../aspose.font/multilanguagestring/). |
| [FontType](../../aspose.font.sources/fontdefinition/fonttype/) { get; } | Obtient le type de police. |
| virtual [PostscriptName](../../aspose.font.sources/fontdefinition/postscriptname/) { get; } | Obtient le nom de la police PostScript. |
| [PostscriptNames](../../aspose.font.sources/fontdefinition/postscriptnames/) { get; } | Obtient les noms de la police PostScript sous forme de [`MultiLanguageString`](../../aspose.font/multilanguagestring/). |

## Méthodes

| Nom | Description |
| --- | --- |
| static [Open](../../aspose.font.sources/fontdefinition/open/#open)(StreamSource, FontType) | Renvoie FontDefinition pour la source du flux de police et le type de police. |
| static [Open](../../aspose.font.sources/fontdefinition/open/#open_1)(string, FontType) | Renvoie FontDefinition pour le fichier de police et le type de police. |

### Voir aussi

* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


