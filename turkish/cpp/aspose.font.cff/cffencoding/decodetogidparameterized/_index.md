---
title: "Aspose::Font::Cff::CffEncoding::DecodeToGidParameterized yöntemi"
linktitle: "DecodeToGidParameterized"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Cff::CffEncoding::DecodeToGidParameterized yöntemi. Parametreli çözümleme yöntemi. C++'da CFF Font tipi için desteklenmez."
type: docs
weight: 200
url: /tr/cpp/aspose.font.cff/cffencoding/decodetogidparameterized/
---
## CffEncoding::DecodeToGidParameterized method


Parametreli çözümleme yöntemi. CFF [Font](../../../aspose.font/font/) tipi için desteklenmez.

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Cff::CffEncoding::DecodeToGidParameterized(const System::SharedPtr<IEncodingParameters> &parameters, uint32_t charCode) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| parameters | const System::SharedPtr\<IEncodingParameters\>\& | [IEncodingParameters](../../../aspose.font/iencodingparameters/) arayüzünün uygulanması. |
| charCode | uint32_t | Glif tanımlayıcısını almak için karakter kodu. |

### ReturnValue

Geçilen charCode ile ilgili glif tanımlayıcısı.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IEncodingParameters](../../../aspose.font/iencodingparameters/)
* Class [CffEncoding](../)
* Namespace [Aspose::Font::Cff](../../)
* Library [Aspose.Font for C++](../../../)
