---
title: "Metodo Aspose::Font::Cff::CffEncoding::GidToUnicode"
linktitle: "GidToUnicode"
second_title: "Aspose.Font per C++"
description: "Metodo Aspose::Font::Cff::CffEncoding::GidToUnicode. Decodifica Gid in Unicode. L'ID del glifo è un numero unico per un glifo, dipendente dal tipo di carattere. L'ID del glifo CFF Font può essere un'istanza della classe (GlyphStringId) o della classe (GlyphUInt32Id) in C++."
type: docs
weight: 800
url: /it/cpp/aspose.font.cff/cffencoding/gidtounicode/
---
## CffEncoding::GidToUnicode method


Decodifica Gid in Unicode. L'ID del glifo è un numero unico per un glifo, dipendente dal tipo di carattere. Il glifo ID CFF [Font](../../../aspose.font/font/) può essere un'istanza della classe ([GlyphStringId](../)) o della classe ([GlyphUInt32Id](../)).

```cpp
uint32_t Aspose::Font::Cff::CffEncoding::GidToUnicode(const System::SharedPtr<Glyphs::GlyphId> &gid) override
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| gid | const System::SharedPtr\<Glyphs::GlyphId\>\& | Identificatore del glifo del simbolo da decodificare. |

### ReturnValue

Valore Unicode relativo all'ID del glifo fornito.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [CffEncoding](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
