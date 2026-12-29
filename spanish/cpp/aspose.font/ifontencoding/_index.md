---
title: "Clase Aspose::Font::IFontEncoding"
linktitle: "IFontEncoding"
second_title: "Aspose.Font para C++"
description: "Clase Aspose::Font::IFontEncoding. Define una interfaz para la codificación de Font en C++."
type: docs
weight: 1400
url: /es/cpp/aspose.font/ifontencoding/
---
## IFontEncoding class


Define una interfaz para la codificación de [Font](../font/).

```cpp
class IFontEncoding : public virtual System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| virtual [DecodeToGid](./decodetogid/)(uint32_t) | Decodifica un código de carácter y devuelve el id del glifo. El id del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de [Type1](../../aspose.font.type1/) es un nombre de glifo, instancia de la clase ([GlyphStringId](../)). El id de TTF es un índice entero, instancia de la clase ([GlyphUInt32Id](../)). Nota: el código de carácter no es necesariamente Unicode. El código de carácter es un índice de carácter en la "tabla" de codificación de [Font](../font/). |
| virtual [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) | Método de decodificación parametrizado. |
| virtual [Encode](./encode/)(uint32_t, uint32_t) | Codifica el glifo. Para fuentes TTF, el charCode es Unicode. |
| virtual [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Decodifica Gid a Unicode. El id del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de [Type1](../../aspose.font.type1/) es un nombre de glifo, instancia de la clase ([GlyphStringId](../)). El id de TTF es un índice entero, instancia de la clase ([GlyphUInt32Id](../)). |
| virtual [UnicodeToGid](./unicodetogid/)(uint32_t) | Decodifica un Unicode y devuelve el id del glifo. El id del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de [Type1](../../aspose.font.type1/) es un nombre de glifo, instancia de la clase ([GlyphStringId](../)). El id de TTF es un índice entero, instancia de la clase ([GlyphUInt32Id](../)). |
## Ver también

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
