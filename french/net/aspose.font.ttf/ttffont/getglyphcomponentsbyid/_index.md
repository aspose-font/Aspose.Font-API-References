---
title: "TtfFont.GetGlyphComponentsById"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode TtfFont. Obtient un glyphe à partir de l'identifiant de glyphe fourni et remplit la liste d'identifiants de glyphes fournie avec les composants de ce glyphe. L'identifiant de glyphe est un numéro unique pour un glyphe qui dépend du type de police. L'identifiant de glyphe d'une police TTF peut être une instance de la classe GlyphStringId ou de la classe GlyphUInt32Id. L'adressage des glyphes par chaîne de caractères est pris en charge pour les polices TTF via le mappage de la table Post. Dans le cas d'une police CFF, les structures CFF sont utilisées pour adresser les glyphes par nom."
type: docs
weight: 190
url: /fr/net/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## GetGlyphComponentsById(GlyphId, GlyphIdList) {#getglyphcomponentsbyid}

Obtient un glyphe à partir de l'identifiant de glyphe fourni et remplit la liste d'identifiants de glyphes fournie avec les composants de ce glyphe. L'identifiant de glyphe est un numéro unique pour un glyphe, qui dépend du type de police. L'identifiant de glyphe d'une police TTF peut être une instance de la classe ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)). L'adressage des glyphes par nom (chaîne) est pris en charge pour les polices TTF via le mappage de la table Post. Dans le cas d'une police CFF, les structures CFF sont utilisées pour adresser les glyphes par nom.

```csharp
public virtual void GetGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| id | GlyphId | Identifiant du glyphe. |
| componentsToPopulate | GlyphIdList | Liste des identifiants de glyphes à remplir. |

## Remarques

Une collection vide componentsToPopulate doit être passée, qui contiendra la liste des identifiants des composants du glyphe.

### Voir aussi

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(string, GlyphIdList) {#getglyphcomponentsbyid_1}

Obtient un glyphe par le nom de glyphe fourni et remplit la liste d'identifiants de glyphes fournie avec les composants de ce glyphe.

```csharp
public void GetGlyphComponentsById(string glyphName, GlyphIdList componentsToPopulate)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| glyphName | Chaîne | Nom du glyphe. |
| componentsToPopulate | GlyphIdList | Liste des identifiants de glyphes à remplir. |

## Remarques

Une collection vide componentsToPopulate doit être passée, qui contiendra la liste des identifiants des composants du glyphe.

### Voir aussi

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(uint, GlyphIdList) {#getglyphcomponentsbyid_2}

Obtient un glyphe par l'index de glyphe fourni et remplit la liste d'identifiants de glyphes fournie avec les composants de ce glyphe.

```csharp
public void GetGlyphComponentsById(uint id, GlyphIdList componentsToPopulate)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| id | UInt32 | Index du glyphe. |
| componentsToPopulate | GlyphIdList | Liste des identifiants de glyphes à remplir. |

## Remarques

Une collection vide componentsToPopulate doit être passée, qui contiendra la liste des identifiants des composants du glyphe.

### Voir aussi

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


