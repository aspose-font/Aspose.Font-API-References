---
title: "Aspose::Font::Ttf::TtfEncoding::DecodeToGidParameterized yöntemi"
linktitle: "DecodeToGidParameterized"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Ttf::TtfEncoding::DecodeToGidParameterized yöntemi. Parametreli sürüm, C++'ta belirli bir CMap tablosunu (unicode değil) kullanmaya izin verir."
type: docs
weight: 200
url: /tr/cpp/aspose.font.ttf/ttfencoding/decodetogidparameterized/
---
## TtfEncoding::DecodeToGidParameterized method


Parametrik sürüm, belirli bir CMap tablosu (unicode değil) kullanılmasına izin verir.

```cpp
System::SharedPtr<Glyphs::GlyphId> Aspose::Font::Ttf::TtfEncoding::DecodeToGidParameterized(const System::SharedPtr<IEncodingParameters> &parameters, uint32_t charCode) override
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| parameters | const System::SharedPtr\<IEncodingParameters\>\& | [IEncodingParameters](../../../aspose.font/iencodingparameters/) arayüzünün uygulanması. |
| charCode | uint32_t | Glif tanımlayıcısını almak için karakter kodu. |

### ReturnValue

Geçilen karakter koduyla ilişkili glif tanımlayıcısı.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [IEncodingParameters](../../../aspose.font/iencodingparameters/)
* Class [TtfEncoding](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
