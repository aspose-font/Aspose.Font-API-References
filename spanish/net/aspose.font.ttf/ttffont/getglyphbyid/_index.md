---
title: "TtfFont.GetGlyphById"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método TtfFont. Devuelve el glifo por su id. El id de glifo es un número único para un glifo que depende del tipo de fuente. El id de glifo de una fuente TTF puede ser una instancia de la clase GlyphStringId o de la clase GlyphUInt32Id. La dirección de glifos por nombre de cadena está soportada para fuentes TTF mediante el mapeo de la tabla Post. En caso de una fuente CFF dentro, se utilizan las estructuras CFF para direccionar glifos por nombre."
type: docs
weight: 180
url: /es/net/aspose.font.ttf/ttffont/getglyphbyid/
---
## GetGlyphById(GlyphId) {#getglyphbyid}

Devuelve el glifo por su id. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de una fuente TTF puede ser una instancia de la clase ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)). La dirección de glifos por nombre (cadena) está soportada para fuentes TTF mediante el mapeo de la tabla Post. En caso de una fuente CFF dentro, se utilizan las estructuras CFF para direccionar glifos por nombre.

```csharp
public override Glyph GetGlyphById(GlyphId id)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| id | GlyphId | Id del glifo. |

### Valor devuelto

Glifo.

### Ver también

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(string) {#getglyphbyid_1}

Devuelve el glifo por nombre de glifo. La dirección de glifos por nombre (string) es compatible con las fuentes TTF mediante el mapeo de la tabla Post. En caso de una Font CFF, se utilizan las estructuras CFF para direccionar los glifos por nombre.

```csharp
public Glyph GetGlyphById(string glyphName)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| glyphName | String | Identificador de cadena de glifo. |

### Valor devuelto

Glifo.

### Ver también

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphById(uint) {#getglyphbyid_2}

Devuelve el glifo por id de glifo.

```csharp
public Glyph GetGlyphById(uint id)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| id | UInt32 | Índice del glifo. |

### Valor devuelto

Glifo.

### Ver también

* class [Glyph](../../../aspose.font.glyphs/glyph/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


