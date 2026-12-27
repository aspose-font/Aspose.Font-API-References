---
title: "Método Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById"
linktitle: "GetGlyphComponentsById"
second_title: "Aspose.Font para C++"
description: "Método Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById. Obtiene un glifo mediante el identificador de glifo proporcionado y llena la lista de identificadores de glifo proporcionada con los componentes de este glifo. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de una Fuente TTF puede ser una instancia de la clase (GlyphStringId) o de la clase (GlyphUInt32Id). La dirección de glifos por nombre (cadena) es compatible con fuentes TTF mediante el mapeo de la tabla Post. En caso de que haya una Fuente CFF dentro, se utilizan las estructuras CFF para direccionar glifos por nombre en C++."
type: docs
weight: 1900
url: /es/cpp/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## TtfFont::GetGlyphComponentsById(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Obtiene un glifo mediante el identificador de glifo proporcionado y llena la lista de identificadores de glifo proporcionada con los componentes de este glifo. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de una fuente TTF [Font](../../../aspose.font/font/) puede ser una instancia de la clase ([GlyphStringId](../)) o de la clase ([GlyphUInt32Id](../)). La dirección de glifos por nombre (cadena) es compatible con fuentes TTF mediante el mapeo de la tabla Post. En caso de que haya una [Font](../../../aspose.font/font/) CFF dentro, se utilizan las estructuras CFF para direccionar glifos por nombre.

```cpp
virtual void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::SharedPtr<Glyphs::GlyphId> &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| id | const System::SharedPtr\<Glyphs::GlyphId\>\& | Identificador de glifo. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Lista de identificadores de glifos a llenar. |
## Observaciones


Debe pasarse una colección vacía componentsToPopulate que contendrá la lista de ids de componentes de glifos.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Obtiene un glifo por el nombre de glifo proporcionado y llena la lista de identificadores de glifos pasada con los componentes de este glifo.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::String &glyphName, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| glyphName | const System::String\& | Nombre del glifo. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Lista de identificadores de glifos a llenar. |
## Observaciones


Debe pasarse una colección vacía componentsToPopulate que contendrá la lista de ids de componentes de glifos.

## Ver también

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Obtiene un glifo por el índice de glifo pasado y llena la lista de identificadores de glifos proporcionada con los componentes de este glifo.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const uint32_t &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| id | const uint32_t\& | Índice de glifo. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Lista de identificadores de glifos a llenar. |
## Observaciones


Debe pasarse una colección vacía componentsToPopulate que contendrá la lista de ids de componentes de glifos.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
