---
title: "TtfFont.GetGlyphComponentsById"
second_title: "Aspose.Font für .NET API-Referenz"
description: "TtfFont Methode. Ruft ein Glyph anhand der übergebenen Glyphen-ID ab und füllt die übergebene Liste von Glyphen-IDs mit den Komponenten dieses Glyphs. Die Glyphen-ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Die Glyphen-ID einer TTF-Schrift kann eine Instanz der Klasse GlyphStringId oder der Klasse GlyphUInt32Id sein. Die Adressierung von Glyphen über Namens‑Strings wird für TTF‑Schriften über die Post‑Tabellen‑Zuordnung unterstützt. Im Fall einer CFF‑Schrift werden innerhalb der CFF‑Strukturen Namen zur Glyphen‑Adressierung verwendet."
type: docs
weight: 190
url: /de/net/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## GetGlyphComponentsById(GlyphId, GlyphIdList) {#getglyphcomponentsbyid}

Ruft ein Glyph anhand der übergebenen Glyphen-ID ab und füllt die übergebene Liste von Glyphen-IDs mit den Komponenten dieses Glyphs. Die Glyphen-ID ist eine eindeutige Nummer für ein Glyph, die vom Schriftarttyp abhängt. Die Glyphen-ID einer TTF‑Schrift kann eine Instanz der ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) Klasse oder der ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)) Klasse sein. Die Adressierung von Glyphen über Namens‑Strings (string) wird für TTF‑Schriften über die Post‑Tabellen‑Zuordnung unterstützt. Im Fall einer CFF‑Schrift werden die CFF‑Strukturen zur Adressierung von Glyphen nach Namen verwendet.

```csharp
public virtual void GetGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| id | GlyphId | Glyph-ID. |
| componentsToPopulate | GlyphIdList | Liste der zu füllenden Glyphen-IDs. |

## Hinweise

Eine leere Sammlung componentsToPopulate sollte übergeben werden, die die Liste der Glyphen-Komponenten-IDs enthält.

### Siehe auch

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(string, GlyphIdList) {#getglyphcomponentsbyid_1}

Liefert ein Glyph anhand des übergebenen Glyph‑Namens und füllt die übergebene Liste von Glyph‑Kennungen mit den Komponenten dieses Glyphs.

```csharp
public void GetGlyphComponentsById(string glyphName, GlyphIdList componentsToPopulate)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| glyphName | String | Glyph-Name. |
| componentsToPopulate | GlyphIdList | Liste der zu füllenden Glyphen-IDs. |

## Hinweise

Eine leere Sammlung componentsToPopulate sollte übergeben werden, die die Liste der Glyphen-Komponenten-IDs enthält.

### Siehe auch

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(uint, GlyphIdList) {#getglyphcomponentsbyid_2}

Liefert ein Glyph anhand des übergebenen Glyph‑Index und füllt die übergebene Liste von Glyph‑Kennungen mit den Komponenten dieses Glyphs.

```csharp
public void GetGlyphComponentsById(uint id, GlyphIdList componentsToPopulate)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| id | UInt32 | Glyph-Index. |
| componentsToPopulate | GlyphIdList | Liste der zu füllenden Glyphen-IDs. |

## Hinweise

Eine leere Sammlung componentsToPopulate sollte übergeben werden, die die Liste der Glyphen-Komponenten-IDs enthält.

### Siehe auch

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


