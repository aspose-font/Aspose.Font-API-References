---
title: "TtfFont.GetGlyphComponentsById"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método TtfFont. Obtiene un glifo mediante el identificador de glifo proporcionado y rellena la lista de identificadores de glifos pasada con los componentes de este glifo. El id del glifo es un número único para un glifo que depende del tipo de fuente. El id de glifo de una fuente TTF puede ser una instancia de la clase GlyphStringId o de la clase GlyphUInt32Id. La dirección de glifos mediante cadena de nombre es compatible con fuentes TTF a través del mapeo de la tabla Post. En caso de fuentes CFF, se utilizan las estructuras CFF para direccionar glifos por nombre."
type: docs
weight: 190
url: /es/net/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## GetGlyphComponentsById(GlyphId, GlyphIdList) {#getglyphcomponentsbyid}

Obtiene un glifo mediante el identificador de glifo proporcionado y rellena la lista de identificadores de glifos pasada con los componentes de este glifo. El id del glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de una fuente TTF puede ser una instancia de la clase ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)). La dirección de glifos mediante cadena (string) es compatible con fuentes TTF a través del mapeo de la tabla Post. En caso de una fuente CFF, se utilizan las estructuras CFF para direccionar glifos por nombre.

```csharp
public virtual void GetGlyphComponentsById(GlyphId id, GlyphIdList componentsToPopulate)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| id | GlyphId | Id del glifo. |
| componentsToPopulate | GlyphIdList | Lista de identificadores de glifos a rellenar. |

## Observaciones

Se debe pasar una colección vacía componentsToPopulate que contendrá la lista de ids de componentes de glifos.

### Ver también

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(string, GlyphIdList) {#getglyphcomponentsbyid_1}

Obtiene un glifo por el nombre de glifo proporcionado y llena la lista de identificadores de glifo pasada con los componentes de este glifo.

```csharp
public void GetGlyphComponentsById(string glyphName, GlyphIdList componentsToPopulate)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| glyphName | String | Nombre del glifo. |
| componentsToPopulate | GlyphIdList | Lista de identificadores de glifos a rellenar. |

## Observaciones

Se debe pasar una colección vacía componentsToPopulate que contendrá la lista de ids de componentes de glifos.

### Ver también

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)

---

## GetGlyphComponentsById(uint, GlyphIdList) {#getglyphcomponentsbyid_2}

Obtiene un glifo por el índice de glifo proporcionado y llena la lista de identificadores de glifo pasada con los componentes de este glifo.

```csharp
public void GetGlyphComponentsById(uint id, GlyphIdList componentsToPopulate)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| id | UInt32 | Índice del glifo. |
| componentsToPopulate | GlyphIdList | Lista de identificadores de glifos a rellenar. |

## Observaciones

Se debe pasar una colección vacía componentsToPopulate que contendrá la lista de ids de componentes de glifos.

### Ver también

* class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* class [TtfFont](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


