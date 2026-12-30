---
title: "Aspose::Font::Ttf::TtfEncoding::DecodeToGidParameterized método"
linktitle: "DecodeToGidParameterized"
second_title: "Aspose.Font para C++"
description: "Aspose::Font::Ttf::TtfEncoding::DecodeToGidParameterized método. La versión parametrizada permite usar una tabla CMap específica (no Unicode) en C++."
type: docs
weight: 200
url: /es/cpp/aspose.font.ttf/ttfencoding/decodetogidparameterized/
---
## TtfEncoding::DecodeToGidParameterized method


La versión parametrizada permite usar una tabla CMap específica (no unicode).

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Ttf::TtfEncoding::DecodeToGidParameterized(const System::SharedPtr<IEncodingParameters> &parameters, uint32_t charCode) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| parameters | const System::SharedPtr\<IEncodingParameters\>\& | Implementación de la [IEncodingParameters](../../../aspose.font/iencodingparameters/) interfaz. |
| charCode | uint32_t | Código de carácter para obtener el identificador de glifo. |

### ReturnValue

Identificador de glifo relacionado con el código de carácter proporcionado.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IEncodingParameters](../../../aspose.font/iencodingparameters/)
* Class [TtfEncoding](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
