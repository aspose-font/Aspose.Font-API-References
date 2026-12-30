---
title: "Aspose::Font::Conversion::TtfToCffConversionOptions sınıfı"
linktitle: "TtfToCffConversionOptions"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Conversion::TtfToCffConversionOptions sınıfı. TrueType yazı tipini CFF formatına dönüştürmek için seçenekleri C++'da temsil eder."
type: docs
weight: 300
url: /tr/cpp/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class


TrueType yazı tipini CFF formatına dönüştürmek için seçenekleri temsil eder.

```cpp
class TtfToCffConversionOptions : public Aspose::Font::Conversion::ConversionOptions
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_CffFontName](./get_cfffontname/)() const | Bir TrueLevel yazı tipini CFF'ye dönüştürürken oluşturulan CFF yazı tipinin adını belirtir. Boş bırakılırsa, orijinal TrueType yazı tipinin adı kullanılır. |
| [get_GenerateCIDKeyedFont](./get_generatecidkeyedfont/)() const | Bir TrueType yazı tipini CFF'ye dönüştürürken CID‑anahtarlı bir CFF yazı tipinin oluşturulup oluşturulmayacağını belirtir. **true** ise, orijinal TrueType yazı tipinden en fazla 65.535 glifin korunmasına izin veren bir CID‑anahtarlı CFF yazı tipi oluşturulur, ancak kodlama bilgisi eklenmez. **false** ise, kodlama bilgisinin korunmasına izin veren, ancak kodlanmış glif sayısını 255 ile sınırlayan normal bir CFF yazı tipi oluşturulur. Varsayılan değer true'dur. |
| [get_Ordering](./get_ordering/)() const | Oluşturulan CID‑anahtarlı CFF yazı tipinin ROS (Registry, Ordering, Supplement) operatörünün Ordering bileşenini belirtir. Bu değer yalnızca [GenerateCIDKeyedFont](../) **true** olarak ayarlandığında kullanılır. Varsayılan değer "Identity". |
| [get_Registry](./get_registry/)() const | Oluşturulan CID‑anahtarlı CFF yazı tipinin ROS (Registry, Ordering, Supplement) operatörünün Registry bileşenini belirtir. Bu değer yalnızca [GenerateCIDKeyedFont](../) **true** olarak ayarlandığında kullanılır. Varsayılan değer "Adobe". |
| [get_Supplement](./get_supplement/)() const | Oluşturulan CID‑anahtarlı CFF yazı tipinin ROS (Registry, Ordering, Supplement) operatörünün Supplement bileşenini belirtir. Bu değer yalnızca [GenerateCIDKeyedFont](../) **true** olarak ayarlandığında kullanılır. Varsayılan değer 0. |
| [get_UpdateStringsStrategy](./get_updatestringsstrategy/)() const | TTF'den CFF formatına yazı tipi dönüştürürken CFF String INDEX yapısındaki dizeleri güncellemek için kullanılan strateji. [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) seçeneği varsayılan olarak kullanılır. |
| [set_CffFontName](./set_cfffontname/)(const System::String\&) | Bir TrueLevel yazı tipini CFF'ye dönüştürürken oluşturulan CFF yazı tipinin adını belirtir. Boş bırakılırsa, orijinal TrueType yazı tipinin adı kullanılır. |
| [set_GenerateCIDKeyedFont](./set_generatecidkeyedfont/)(bool) | Bir TrueType yazı tipini CFF'ye dönüştürürken CID‑anahtarlı bir CFF yazı tipinin oluşturulup oluşturulmayacağını belirtir. **true** ise, orijinal TrueType yazı tipinden en fazla 65.535 glifin korunmasına izin veren bir CID‑anahtarlı CFF yazı tipi oluşturulur, ancak kodlama bilgisi eklenmez. **false** ise, kodlama bilgisinin korunmasına izin veren, ancak kodlanmış glif sayısını 255 ile sınırlayan normal bir CFF yazı tipi oluşturulur. Varsayılan değer true'dur. |
| [set_Ordering](./set_ordering/)(const System::String\&) | Oluşturulan CID‑anahtarlı CFF yazı tipinin ROS (Registry, Ordering, Supplement) operatörünün Ordering bileşenini belirtir. Bu değer yalnızca [GenerateCIDKeyedFont](../) **true** olarak ayarlandığında kullanılır. Varsayılan değer "Identity". |
| [set_Registry](./set_registry/)(const System::String\&) | Oluşturulan CID‑anahtarlı CFF yazı tipinin ROS (Registry, Ordering, Supplement) operatörünün Registry bileşenini belirtir. Bu değer yalnızca [GenerateCIDKeyedFont](../) **true** olarak ayarlandığında kullanılır. Varsayılan değer "Adobe". |
| [set_Supplement](./set_supplement/)(int32_t) | Oluşturulan CID‑anahtarlı CFF yazı tipinin ROS (Registry, Ordering, Supplement) operatörünün Supplement bileşenini belirtir. Bu değer yalnızca [GenerateCIDKeyedFont](../) **true** olarak ayarlandığında kullanılır. Varsayılan değer 0. |
| [set_UpdateStringsStrategy](./set_updatestringsstrategy/)(CffDataProviders::CffUpdateStringIndexStrategy) | TTF'den CFF formatına yazı tipi dönüştürürken CFF String INDEX yapısındaki dizeleri güncellemek için kullanılan strateji. [CffDataProviders::CffUpdateStringIndexStrategy::SearchForDuplicates](../../aspose.font.cffdataproviders/cffupdatestringindexstrategy/) seçeneği varsayılan olarak kullanılır. |
| [TtfToCffConversionOptions](./ttftocffconversionoptions/)() |  |
## Ayrıca Bakınız

* Class [ConversionOptions](../conversionoptions/)
* Namespace [Aspose::Font::Conversion](../)
* Library [Aspose.Font for C++](../../)
