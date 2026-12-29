---
title: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById method"
linktitle: "GetGlyphComponentsById"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById yöntemi. Verilen glif tanımlayıcısı ile bir glifi alır ve bu glifin bileşenleriyle verilen glif tanımlayıcıları listesini doldurur. Glif kimliği, font tipine bağlı olarak bir glif için benzersiz bir sayıdır. TTF Font glif kimliği, (GlyphStringId) sınıfı ya da (GlyphUInt32Id) sınıfının bir örneği olabilir. İsim (string) glif adreslemesi, TTF Fontlar için Post tablo eşlemesi aracılığıyla desteklenir. CFF Font içinde ise, CFF yapıları C++'da glifleri isimle adreslemek için kullanılır."
type: docs
weight: 1900
url: /tr/cpp/aspose.font.ttf/ttffont/getglyphcomponentsbyid/
---
## TtfFont::GetGlyphComponentsById(const System::SharedPtr\<Glyphs::GlyphId\>\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Verilen glif tanımlayıcısı ile bir glifi alır ve bu glifin bileşenleriyle verilen glif tanımlayıcıları listesini doldurur. Glif kimliği, font tipine bağlı olarak bir glif için benzersiz bir sayıdır. TTF [Font](../../../aspose.font/font/) glif kimliği, ([GlyphStringId](../)) sınıfı ya da ([GlyphUInt32Id](../)) sınıfının bir örneği olabilir. İsim (string) glif adreslemesi, TTF Fontlar için Post tablo eşlemesi aracılığıyla desteklenir. CFF [Font](../../../aspose.font/font/) içinde ise, CFF yapıları isimle glifleri adreslemek için kullanılır.

```cpp
virtual void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::SharedPtr<Glyphs::GlyphId> &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kimlik | const System::SharedPtr\<Glyphs::GlyphId\>\& | Glyph kimliği. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Doldurulacak glif tanımlayıcıları listesi. |
## Açıklamalar


Boş koleksiyon componentsToPopulate, glif bileşenleri kimlik listesi içerecek şekilde geçirilmelidir.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const System::String\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Verilen glif adıyla bir glif alır ve bu glifin bileşenleriyle glif tanımlayıcıları listesini doldurur.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const System::String &glyphName, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphName | const System::String\& | Glif adı. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Doldurulacak glif tanımlayıcıları listesi. |
## Açıklamalar


Boş koleksiyon componentsToPopulate, glif bileşenleri kimlik listesi içerecek şekilde geçirilmelidir.

## Ayrıca Bakınız

* Class [String](../../../system/string/)
* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
## TtfFont::GetGlyphComponentsById(const uint32_t\&, const System::SharedPtr\<Glyphs::GlyphIdList\>\&) method


Verilen glif indeksiyle bir glif alır ve bu glifin bileşenleriyle glif tanımlayıcıları listesini doldurur.

```cpp
void Aspose::Font::Ttf::TtfFont::GetGlyphComponentsById(const uint32_t &id, const System::SharedPtr<Glyphs::GlyphIdList> &componentsToPopulate)
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kimlik | const uint32_t\& | Glif indeksi. |
| componentsToPopulate | const System::SharedPtr\<Glyphs::GlyphIdList\>\& | Doldurulacak glif tanımlayıcıları listesi. |
## Açıklamalar


Boş koleksiyon componentsToPopulate, glif bileşenleri kimlik listesi içerecek şekilde geçirilmelidir.

## Ayrıca Bakınız

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [GlyphIdList](../../../aspose.font.glyphs/glyphidlist/)
* Class [TtfFont](../)
* Namespace [Aspose::Font::Ttf](../../)
* Library [Aspose.Font for C++](../../../)
