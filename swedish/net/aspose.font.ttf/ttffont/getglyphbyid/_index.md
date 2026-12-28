---
title: "TtfFont.GetGlyphById"
second_title: "Aspose.Font för .NET API-referens"
description: "TtfFont-metod. Returnerar glyf via glyfid. Glyfid är ett unikt nummer för en glyf som är beroende av teckensnittstyp. TTF-teckensnittets glyfid kan vara en instans av GlyphStringId-klassen eller GlyphUInt32Id-klassen. Namnsträngsglyfadressering stöds för TTF-teckensnitt via Post-tabellmappning. Om CFF-teckensnittet finns används CFF-strukturerna för att adressera glyfer efter namn."
type: docs
weight: 180
url: /sv/net/aspose.font.ttf/ttffont/getglyphbyid/
---
## GetGlyphById(GlyphId) {#getglyphbyid}

Returnerar glyf via glyfid. Glyfid är ett unikt nummer för en glyf, som är beroende av teckensnittstyp. TTF-teckensnittets glyfid kan vara en instans av ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) klass eller ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) klass. Namn (sträng) glyfadressering stöds för TTF-teckensnitt via Post-tabellmappning. Om CFF-teckensnitt finns, används CFF-strukturerna för att adressera glyfer efter namn.

```csharp
public override Glyph GetGlyphById(GlyphId id)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| id | GlyphId | Tecken‑id. |

### Returvärde

Glyf.

### Se även

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(string) {#getglyphbyid_1}

Returnerar glyph efter glyph‑namn. Namn (sträng) glyph‑adressering stöds för TTF‑fonter via Post‑tabellmappning. Om en CFF‑font finns inuti används CFF‑strukturerna för att adressera glyphs efter namn.

```csharp
public Glyph GetGlyphById(string glyphName)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphName | Sträng | Glyph-strängidentifierare. |

### Returvärde

Glyf.

### Se även

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(uint) {#getglyphbyid_2}

Returnerar glyph efter glyph‑id.

```csharp
public Glyph GetGlyphById(uint id)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| id | UInt32 | Teckenindex. |

### Returvärde

Glyf.

### Se även

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


