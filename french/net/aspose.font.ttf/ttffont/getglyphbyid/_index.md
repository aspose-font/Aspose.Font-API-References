---
title: "TtfFont.GetGlyphById"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode TtfFont. Renvoie le glyphe par son identifiant de glyphe. L'identifiant de glyphe est un nombre unique pour un glyphe qui dépend du type de police. L'identifiant de glyphe d'une police TTF peut être une instance de la classe GlyphStringId ou de la classe GlyphUInt32Id. L'adressage des glyphes par nom de chaîne est pris en charge pour les polices TTF via le mappage de la table Post. Dans le cas d'une police CFF, les structures CFF sont utilisées pour adresser les glyphes par nom."
type: docs
weight: 180
url: /fr/net/aspose.font.ttf/ttffont/getglyphbyid/
---
## GetGlyphById(GlyphId) {#getglyphbyid}

Renvoie le glyphe par son identifiant de glyphe. L'identifiant de glyphe est un nombre unique pour un glyphe, qui dépend du type de police. L'identifiant de glyphe d'une police TTF peut être une instance de la classe ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)). L'adressage des glyphes par nom de chaîne (string) est pris en charge pour les polices TTF via le mappage de la table Post. Dans le cas d'une police CFF, les structures CFF sont utilisées pour adresser les glyphes par nom.

```csharp
public override Glyph GetGlyphById(GlyphId id)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| id | GlyphId | Identifiant du glyphe. |

### Valeur de retour

Glyphe.

### Voir aussi

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(string) {#getglyphbyid_1}

Renvoie le glyphe par son nom. L'adressage des glyphes par nom (chaîne) est pris en charge pour les fonts TTF via le mappage de la table Post. Dans le cas d'une Font CFF, les structures CFF sont utilisées pour adresser les glyphes par nom.

```csharp
public Glyph GetGlyphById(string glyphName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| glyphName | Chaîne | Identifiant de chaîne de glyphe. |

### Valeur de retour

Glyphe.

### Voir aussi

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(uint) {#getglyphbyid_2}

Renvoie le glyphe par son identifiant.

```csharp
public Glyph GetGlyphById(uint id)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| id | UInt32 | Index du glyphe. |

### Valeur de retour

Glyphe.

### Voir aussi

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


