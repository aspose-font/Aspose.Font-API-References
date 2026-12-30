---
title: "TtfFont.GetGlyphById"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo TtfFont. Restituisce il glifo tramite l'ID del glifo. L'ID del glifo è un numero univoco per un glifo, dipendente dal tipo di carattere. L'ID del glifo di un Font TTF può essere un'istanza della classe GlyphStringId o della classe GlyphUInt32Id. L'indirizzamento dei glifi per nome (stringa) è supportato per i Font TTF tramite la mappatura della tabella Post. Nel caso di un Font CFF, le strutture CFF sono utilizzate per indirizzare i glifi per nome"
type: docs
weight: 180
url: /it/net/aspose.font.ttf/ttffont/getglyphbyid/
---
## GetGlyphById(GlyphId) {#getglyphbyid}

Restituisce il glifo tramite l'ID del glifo. L'ID del glifo è un numero univoco per un glifo, dipendente dal tipo di carattere. L'ID del glifo di un Font TTF può essere un'istanza della classe ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) o della classe ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)). L'indirizzamento dei glifi per nome (stringa) è supportato per i Font TTF tramite la mappatura della tabella Post. Nel caso di un Font CFF, le strutture CFF sono utilizzate per indirizzare i glifi per nome.

```csharp
public override Glyph GetGlyphById(GlyphId id)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| id | GlyphId | ID glifo. |

### Valore di ritorno

Glifo.

### Vedi anche

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(string) {#getglyphbyid_1}

Restituisce il glifo per nome glifo. L'indirizzamento dei glifi per nome (stringa) è supportato per i font TTF tramite la mappatura della tabella Post. Nel caso di un Font CFF, le strutture CFF sono utilizzate per indirizzare i glifi per nome.

```csharp
public Glyph GetGlyphById(string glyphName)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| glyphName | Stringa | Identificatore di stringa del glifo. |

### Valore di ritorno

Glifo.

### Vedi anche

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(uint) {#getglyphbyid_2}

Restituisce il glifo per ID glifo.

```csharp
public Glyph GetGlyphById(uint id)
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| id | UInt32 | Indice del glifo. |

### Valore di ritorno

Glifo.

### Vedi anche

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


