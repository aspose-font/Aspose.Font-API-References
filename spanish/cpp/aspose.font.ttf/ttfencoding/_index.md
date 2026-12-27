---
title: "Aspose::Font::Ttf::TtfEncoding clase"
linktitle: "TtfEncoding"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::Ttf::TtfEncoding clase. Representa la codificación de la fuente TTF en C++."
type: docs
weight: 400
url: /es/cpp/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class


Representa la codificación de la [Font](../../aspose.font/font/) TTF.

```cpp
class TtfEncoding : public Aspose::Font::IFontEncoding
```

## Métodos

| Método | Descripción |
| --- | --- |
| [DecodeToGid](./decodetogid/)(uint32_t) override | La implementación DecodeToGlyphId de la [Font](../../aspose.font/font/) TTF busca la tabla unicode y devuelve el id del glifo para el carácter unicode. El id del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de [Type1](../../aspose.font.type1/) es un nombre de glifo, instancia de la clase ([GlyphStringId](../)). El id de TTF es un índice entero, instancia de la clase ([GlyphUInt32Id](../)). |
| [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) override | La versión parametrizada permite usar una tabla CMap específica (no unicode). |
| [Encode](./encode/)(uint32_t, uint32_t) override | Codifica el glifo. Para fuentes TTF el código de carácter es unicode. |
| [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Decodifica el id del glifo a unicode. El id del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de [Type1](../../aspose.font.type1/) es un nombre de glifo, instancia de la clase ([GlyphStringId](../)). El id de TTF es un índice entero, instancia de la clase ([GlyphUInt32Id](../)). |
| [UnicodeToGid](./unicodetogid/)(uint32_t) override | Decodifica un unicode y devuelve el id del glifo. |
## Ver también

* Class [IFontEncoding](../../aspose.font/ifontencoding/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
