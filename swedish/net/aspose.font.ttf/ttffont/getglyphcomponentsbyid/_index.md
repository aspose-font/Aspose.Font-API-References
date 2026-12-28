---
title: "TtfFont.GetGlyphComponentsById"
second_title: "Aspose.Font för .NET API-referens"
description: "TtfFont-metod. Hämtar ett tecken med den angivna teckenidentifieraren och fyller den angivna listan med teckenidentifierare med komponenterna för detta tecken. Tecken‑id är ett unikt nummer för ett tecken som är beroende av teckensnittstyp. TTF‑teckensnittets tecken‑id kan vara en instans av GlyphStringId‑klass eller GlyphUInt32Id‑klass. Namnsträng‑adressning av tecken stöds för TTF‑teckensnitt via Post‑tabellmappning. Vid CFF‑teckensnitt används CFF‑strukturerna för att adressera tecken efter namn."
type: docs
weight: 190
url: /sv/net/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## GetGlyphComponentsById(GlyphId, GlyphIdList) {#getglyphcomponentsbyid}

Hämtar ett tecken med den angivna teckenidentifieraren och fyller den angivna listan med teckenidentifierare med komponenterna för detta tecken. Tecken‑id är ett unikt nummer för ett tecken, vilket är beroende av teckensnittstyp. TTF‑teckensnittets tecken‑id kan vara en instans av ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/))‑klass eller ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/))‑klass. Namn (string) teckenadressning stöds för TTF‑teckensnitt via Post‑tabellmappning. Vid CFF‑teckensnitt används CFF‑strukturerna för att adressera tecken efter namn.

```csharp
public virtual void GetGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| id | GlyphId | Tecken‑id. |
| componentsToPopulate | GlyphIdList | Lista med teckenidentifierare att fylla. |

## Anmärkningar

En tom samling componentsToPopulate bör skickas som kommer att innehålla listan med teckenkomponent‑id.

### Se även

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(string, GlyphIdList) {#getglyphcomponentsbyid_1}

Hämtar en glyph med det angivna glyph‑namnet och fyller den medföljande listan med glyph‑identifierare med komponenterna i denna glyph.

```csharp
public void GetGlyphComponentsById(string glyphName, GlyphIdList componentsToPopulate)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| glyphName | Sträng | Teckennamn. |
| componentsToPopulate | GlyphIdList | Lista med teckenidentifierare att fylla. |

## Anmärkningar

En tom samling componentsToPopulate bör skickas som kommer att innehålla listan med teckenkomponent‑id.

### Se även

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(uint, GlyphIdList) {#getglyphcomponentsbyid_2}

Hämtar en glyph med det angivna glyph‑indexet och fyller den medföljande listan med glyph‑identifierare med komponenterna i denna glyph.

```csharp
public void GetGlyphComponentsById(uint id, GlyphIdList componentsToPopulate)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| id | UInt32 | Teckenindex. |
| componentsToPopulate | GlyphIdList | Lista med teckenidentifierare att fylla. |

## Anmärkningar

En tom samling componentsToPopulate bör skickas som kommer att innehålla listan med teckenkomponent‑id.

### Se även

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


