---
title: "Sınıf TopDictDataProvider"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.CffDataProviders.TopDictDataProvider sınıfı. CFF Top DICT yapısını okuma/güncelleme işlevselliğini bildirir"
type: docs
weight: 120
url: /tr/net/aspose.font.cffdataproviders/topdictdataprovider/
---
## TopDictDataProvider class

CFF Top DICT yapısını okuma/güncelleme işlevselliğini bildirir.

```csharp
public abstract class TopDictDataProvider
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [BaseFontName](../../aspose.font.cffdataproviders/topdictdataprovider/basefontname/) { get; set; } | Alır/ayarlar BaseFontName. |
| [CidCount](../../aspose.font.cffdataproviders/topdictdataprovider/cidcount/) { get; set; } | Alır/ayarlar CIDCount. |
| [CidFontRevision](../../aspose.font.cffdataproviders/topdictdataprovider/cidfontrevision/) { get; set; } | Alır/ayarlar CIDFontRevision. |
| [CidFontType](../../aspose.font.cffdataproviders/topdictdataprovider/cidfonttype/) { get; set; } | Alır/ayarlar CIDFontType. |
| [CidFontVersion](../../aspose.font.cffdataproviders/topdictdataprovider/cidfontversion/) { get; set; } | Alır/ayarlar CIDFontVersion. |
| [Copyright](../../aspose.font.cffdataproviders/topdictdataprovider/copyright/) { get; set; } | Alır/ayarlar Copyright. |
| [FamilyName](../../aspose.font.cffdataproviders/topdictdataprovider/familyname/) { get; set; } | Alır/ayarlar FamilyName. |
| [FontBBox](../../aspose.font.cffdataproviders/topdictdataprovider/fontbbox/) { get; set; } | Alır/ayarlar FontBBox. |
| [FontMatrix](../../aspose.font.cffdataproviders/topdictdataprovider/fontmatrix/) { get; set; } | Alır/ayarlar FontMatrix. |
| [FontName](../../aspose.font.cffdataproviders/topdictdataprovider/fontname/) { get; set; } | Alır/ayarlar FontName. |
| [FullName](../../aspose.font.cffdataproviders/topdictdataprovider/fullname/) { get; set; } | Alır/ayarlar FullName. |
| [IsFixedPitch](../../aspose.font.cffdataproviders/topdictdataprovider/isfixedpitch/) { get; set; } | Alır/ayarlar isFixedPitch alanı için değeri. |
| [ItalicAngle](../../aspose.font.cffdataproviders/topdictdataprovider/italicangle/) { get; set; } | Alır/ayar ItalicAngle. |
| [Notice](../../aspose.font.cffdataproviders/topdictdataprovider/notice/) { get; set; } | Alır/ayar Notice. |
| [PaintType](../../aspose.font.cffdataproviders/topdictdataprovider/painttype/) { get; set; } | Alır/ayar PaintType. |
| [PostScript](../../aspose.font.cffdataproviders/topdictdataprovider/postscript/) { get; set; } | Alır/ayar PostScript. |
| [PrivateDictProvider](../../aspose.font.cffdataproviders/topdictdataprovider/privatedictprovider/) { get; } | Geçerli üst seviye sözlük için Private DICT sağlayıcısını alır; eğer Private sözlüğü mevcut değilse NULL döndürür. |
| [StrokeWidth](../../aspose.font.cffdataproviders/topdictdataprovider/strokewidth/) { get; set; } | Alır/ayar StrokeWidth. |
| [SyntheticBase](../../aspose.font.cffdataproviders/topdictdataprovider/syntheticbase/) { get; set; } | Alır/ayar SyntheticBase. |
| [UidBase](../../aspose.font.cffdataproviders/topdictdataprovider/uidbase/) { get; set; } | Alır/ayar UIDBase. |
| [UnderlinePosition](../../aspose.font.cffdataproviders/topdictdataprovider/underlineposition/) { get; set; } | Alır/ayar UnderlinePosition. |
| [UnderlineThickness](../../aspose.font.cffdataproviders/topdictdataprovider/underlinethickness/) { get; set; } | Alır/ayar UnderlineThickness. |
| [UniqueId](../../aspose.font.cffdataproviders/topdictdataprovider/uniqueid/) { get; set; } | Alır/ayar UniqueID. |
| [Version](../../aspose.font.cffdataproviders/topdictdataprovider/version/) { get; set; } | Alır/ayar version. |
| [Weight](../../aspose.font.cffdataproviders/topdictdataprovider/weight/) { get; set; } | Alır/ayar Weight. |
| [Xuid](../../aspose.font.cffdataproviders/topdictdataprovider/xuid/) { get; set; } | Alır/ayar XUID. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [GetRos](../../aspose.font.cffdataproviders/topdictdataprovider/getros/#getros)(out int, out int, out int) | ROS(Registry Ordering Supplement) alanının (operator) değerlerini alır. Çıktı dize türleri için dize tanımlayıcıları (SID) kullanılır. |
| [GetRos](../../aspose.font.cffdataproviders/topdictdataprovider/getros/#getros_1)(out string, out string, out int) | ROS(Registry Ordering Supplement) alanının (operator) değerlerini alır. |
| [SetBaseFontName](../../aspose.font.cffdataproviders/topdictdataprovider/setbasefontname/)(string) | BaseFontName alanı için dize değerini ayarlar ve yeni ayarlanan dize değeriyle ilişkili SID'yi döndürür. |
| [SetBaseFontNameSid](../../aspose.font.cffdataproviders/topdictdataprovider/setbasefontnamesid/)(int) | CFF Top DICT verilerinde BaseFontName alanı için SID (dize tanımlayıcısı) değerini günceller. |
| [SetCopyright](../../aspose.font.cffdataproviders/topdictdataprovider/setcopyright/)(string) | Copyright alanı için dize değerini ayarlar ve yeni ayarlanan dize değeriyle ilişkili SID'yi döndürür. |
| [SetCopyrightSid](../../aspose.font.cffdataproviders/topdictdataprovider/setcopyrightsid/)(int) | CFF Top DICT verilerinde Copyright alanı için SID (dize tanımlayıcısı) değerini günceller. |
| [SetFamilyName](../../aspose.font.cffdataproviders/topdictdataprovider/setfamilyname/)(string) | FamilyName alanı için dize değerini ayarlar ve yeni ayarlanan dize değeriyle ilişkili SID'yi döndürür. |
| [SetFamilyNameSid](../../aspose.font.cffdataproviders/topdictdataprovider/setfamilynamesid/)(int) | CFF Top DICT verilerinde FamilyName alanı için SID (dize tanımlayıcısı) değerini günceller. |
| [SetFontName](../../aspose.font.cffdataproviders/topdictdataprovider/setfontname/)(string) | FontName alanı için dize değerini ayarlar ve yeni ayarlanan dize değeriyle ilişkili SID'yi döndürür. |
| [SetFontNameSid](../../aspose.font.cffdataproviders/topdictdataprovider/setfontnamesid/)(int) | CFF Top DICT verilerinde FontName alanı için SID (dize tanımlayıcısı) değerini günceller. |
| [SetFullName](../../aspose.font.cffdataproviders/topdictdataprovider/setfullname/)(string) | FullName alanı için dize değerini ayarlar ve yeni ayarlanan dize değeriyle ilişkili SID'yi döndürür. |
| [SetFullNameSid](../../aspose.font.cffdataproviders/topdictdataprovider/setfullnamesid/)(int) | CFF Top DICT verilerindeki FullName alanı için SID(string identifier) değerini günceller. |
| [SetNotice](../../aspose.font.cffdataproviders/topdictdataprovider/setnotice/)(string) | Notice alanı(operator) için dize değerini ayarlar ve yeni ayarlanan dize değeriyle ilişkili SID'yi döndürür. |
| [SetNoticeSid](../../aspose.font.cffdataproviders/topdictdataprovider/setnoticesid/)(int) | CFF Top DICT verilerindeki Notice alanı(operator) için SID(string identifier) değerini günceller. |
| [SetPostScript](../../aspose.font.cffdataproviders/topdictdataprovider/setpostscript/)(string) | PostScript alanı için dize değerini ayarlar ve yeni ayarlanan dize değeriyle ilişkili SID'yi döndürür. |
| [SetPostScriptSid](../../aspose.font.cffdataproviders/topdictdataprovider/setpostscriptsid/)(int) | CFF Top DICT verilerindeki PostScript alanı için SID(string identifier) değerini günceller. |
| [SetRos](../../aspose.font.cffdataproviders/topdictdataprovider/setros/#setros)(int, int, int) | ROS(Registry Ordering Supplement) alanı(operator) için değerleri ayarlar. Kayıt ve sıralama parametreleri için dize tanımlayıcıları (SID) kullanılmalıdır. |
| [SetRos](../../aspose.font.cffdataproviders/topdictdataprovider/setros/#setros_1)(string, string, int) | ROS(Registry Ordering Supplement) alanı(operator) için değerleri ayarlar. |
| [SetVersion](../../aspose.font.cffdataproviders/topdictdataprovider/setversion/)(string) | version alanı(operator) için dize değerini ayarlar ve yeni ayarlanan dize değeriyle ilişkili SID'yi döndürür. |
| [SetVersionSid](../../aspose.font.cffdataproviders/topdictdataprovider/setversionsid/)(int) | CFF Top DICT verilerindeki version alanı (operator) için SID (string identifier) değerini günceller. |
| [SetWeight](../../aspose.font.cffdataproviders/topdictdataprovider/setweight/)(string) | Weight alanı için dize değerini ayarlar ve yeni ayarlanan dize değeriyle ilişkili SID'yi döndürür. |
| [SetWeightSid](../../aspose.font.cffdataproviders/topdictdataprovider/setweightsid/)(int) | CFF Top DICT verilerindeki Weight alanı için SID(string identifier) değerini günceller. |

### Ayrıca Bakınız

* namespace [Aspose.Font.CffDataProviders](../../aspose.font.cffdataproviders/)
* assembly [Aspose.Font](../../)


