---
title: "TtfFont.GetGlyphById"
second_title: "Aspose.Font für .NET API-Referenz"
description: "TtfFont-Methode. Gibt ein Glyph anhand der Glyph-ID zurück. Die Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Die Glyph-ID einer TTF-Schrift kann eine Instanz der Klasse GlyphStringId oder der Klasse GlyphUInt32Id sein. Die Adressierung von Glyphs über Namens‑Strings wird für TTF‑Schriften über die Post‑Tabellen‑Zuordnung unterstützt. Im Fall einer CFF‑Schrift werden die CFF‑Strukturen verwendet, um Glyphs über ihren Namen anzusprechen."
type: docs
weight: 180
url: /de/net/aspose.font.ttf/ttffont/getglyphbyid/
---
## GetGlyphById(GlyphId) {#getglyphbyid}

Gibt ein Glyph anhand der Glyph-ID zurück. Die Glyph-ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Die Glyph-ID einer TTF‑Schrift kann eine Instanz der Klasse ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/))-Klasse oder der Klasse ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/))-Klasse sein. Die Adressierung von Glyphs über Namens‑Strings wird für TTF‑Schriften über die Post‑Tabellen‑Zuordnung unterstützt. Im Fall einer CFF‑Schrift werden die CFF‑Strukturen verwendet, um Glyphs über ihren Namen anzusprechen.

```csharp
public override Glyph GetGlyphById(GlyphId id)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| id | GlyphId | Glyph-ID. |

### Rückgabewert

Glyph.

### Siehe auch

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(string) {#getglyphbyid_1}

Gibt das Glyph anhand des Glyph‑Namens zurück. Die Namens‑(String‑)Glyph‑Adressierung wird für TTF‑Schriftarten über die Post‑Tabellenzuordnung unterstützt. Im Fall einer CFF‑Schriftart werden die CFF‑Strukturen verwendet, um Glyphs per Name zu adressieren.

```csharp
public Glyph GetGlyphById(string glyphName)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| glyphName | String | Glyph‑String‑Bezeichner. |

### Rückgabewert

Glyph.

### Siehe auch

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(uint) {#getglyphbyid_2}

Gibt das Glyph anhand der Glyph‑ID zurück.

```csharp
public Glyph GetGlyphById(uint id)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| id | UInt32 | Glyph-Index. |

### Rückgabewert

Glyph.

### Siehe auch

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


