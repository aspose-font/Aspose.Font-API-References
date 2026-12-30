---
title: "Enum TtfNameTable.NameId"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.TtfTables.TtfNameTableNameId enum. NameId'i temsil eder."
type: docs
weight: 1270
url: /tr/net/aspose.font.ttftables/ttfnametable.nameid/
---
## TtfNameTable.NameId enumeration

NameId'yi temsil eder.

```csharp
public enum NameId : ushort
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
| CopyrightNotice | `0` | 0 Telif hakkı bildirimi. |
| FontFamily | `1` | 1 Yazı Tipi Ailesi. Bu dize, kullanıcının Macintosh platformlarında gördüğü Yazı Tipi ailesi adıdır. |
| FontSubfamily | `2` | 2 Yazı Tipi Alt Ailesi. Bu dize, kullanıcının Macintosh platformlarında gördüğü Yazı Tipi ailesidir. |
| UniqueFontId | `3` | 3 Benzersiz alt aile tanımlaması (Apple spesifikasyonu). 3 Benzersiz Yazı Tipi tanımlayıcısı (MS spesifikasyonu). |
| FullName | `4` | 4 Yazı Tipinin tam adı. |
| Version | `5` | 5 İsim tablosunun sürümü. |
| PostScriptName | `6` | 6 Yazı Tipinin PostScript adı. Not: Bir Yazı Tipinin yalnızca bir PostScript adı olabilir ve bu ad ASCII olmalıdır. |
| TrademarkNotice | `7` | 7 Ticari marka bildirimi. |
| ManufacturerName | `8` | 8 Üretici adı. |
| DesignerName | `9` | 9 Tasarımcı; yazı tipinin tasarımcısının adı. |
| Description | `10` | 10 Açıklama; yazı tipinin tanımı. Revizyon bilgileri, kullanım önerileri, tarihçe, özellikler vb. içerebilir. |
| UrlVendor | `11` | 11 Yazı Tipi satıcısının URL'si (protokolle birlikte, ör. http://, ftp://). URL içinde benzersiz bir seri numarası gömülü ise, bu Yazı Tipini kaydetmek için kullanılabilir. |
| UrlDesigner | `12` | 12 Yazı Tipi tasarımcısının URL'si (protokolle birlikte, ör. http://, ftp://). |
| LicenseDescription | `13` | 13 Lisans açıklaması; Yazı Tipinin yasal olarak nasıl kullanılabileceğinin tanımı veya lisanslı kullanım için farklı örnek senaryolar. Bu alan sade bir dille, hukuki jargon olmadan yazılmalıdır. |
| LicenseInfoUrl | `14` | 14 Lisans bilgisi URL'si, ek lisans bilgilerinin bulunabileceği yer. |
| PreferredFamily | `16` | 15 Ayrılmış 16 Tercih Edilen Aile (yalnızca Windows); Windows'ta, Aile adı Yazı Tipi menüsünde gösterilir; Alt Aile adı Stil adı olarak sunulur. Tarihsel nedenlerle, Yazı Tipi aileleri en fazla dört stil içerir, ancak tasarımcılar bir aileye dörtten fazla yazı tipi gruplayabilir. Tercih Edilen Aile ve Tercih Edilen Alt Aile kimlikleri, tasarımcıların tercih edilen aile/alt aile gruplamalarını eklemelerine olanak tanır. Bu kimlikler yalnızca 1 ve 2 numaralı kimliklerden farklıysa bulunur. |
| PreferredSubfamily | `17` | 17 Tercih Edilen Alt Aile (yalnızca Windows); Windows'ta, Aile adı Yazı Tipi menüsünde gösterilir; Alt Aile adı Stil adı olarak sunulur. Tarihsel nedenlerle, Yazı Tipi aileleri en fazla dört stil içerir, ancak tasarımcılar bir aileye dörtten fazla yazı tipi gruplayabilir. Tercih Edilen Aile ve Tercih Edilen Alt Aile kimlikleri, tasarımcıların tercih edilen aile/alt aile gruplamalarını eklemelerine olanak tanır. Bu kimlikler yalnızca 1 ve 2 numaralı kimliklerden farklıysa bulunur. |
| CompatibleFull | `18` | 18 Uyumluluk Tam (yalnızca Macintosh); Macintosh'ta menü adı Yazı Tipi kaynağı kullanılarak oluşturulur. Bu genellikle Tam Ad ile eşleşir. Eğer Yazı Tipi adının Tam Ad'dan farklı görünmesini isterseniz, ID 18'de Uyumluluk Tam Adını ekleyebilirsiniz. Bu ad Mac OS tarafından kullanılmaz, ancak uygulama geliştiricileri (ör. Adobe) tarafından kullanılabilir. |
| SampleText | `19` | 19 Örnek metin. Bu, Yazı Tipi adı olabileceği gibi, tasarımcının Yazı Tipinin nasıl göründüğünü göstermek için en iyi örnek olduğunu düşündüğü herhangi bir metin de olabilir. |
| PostScriptCID | `20` | Bir yazı tipinde bulunması, nameID 6'nın bir PostScript yazı tipi adı içerdiği ve bu adın, PostScript yorumlayıcısında yazı tipini çağırmak için “composefont” çağrısıyla kullanılmak üzere tasarlandığı anlamına gelir. |
| WwsFamilyName | `21` | ID 16 ve 17 için girişler WWS modeline uymadığında, WWS uyumlu bir aile adı sağlamak için kullanılır. |
| WwsSubfamilyName | `22` | ID 21 ile birlikte kullanıldığında, bu kimlik, ID 16 ve 17 için girişler WWS modeline uymadığında yalnızca ağırlık, genişlik ve eğim özelliklerini yansıtan WWS uyumlu bir alt aile adı sağlar. |
| LightBackground | `23` | Bu kimlik, CPAL tablosunun Palet Etiketleri Dizisi'nde kullanılırsa, CPAL tablosundaki ilgili renk paletinin beyaz gibi açık bir arka plan üzerinde yazı tipini görüntülerken kullanılmasının uygun olduğunu belirtir. |
| DarkBackground | `24` | Bu kimlik, CPAL tablosunun Palet Etiketleri Dizisi'nde kullanılırsa, CPAL tablosundaki ilgili renk paletinin siyah gibi koyu bir arka plan üzerinde yazı tipini görüntülerken kullanılmasının uygun olduğunu belirtir. |
| VariationsPostScriptNamePrefix | `25` | Değişken bir fontta mevcutsa, Varyasyon Fontları için PostScript Adı Oluşturma algoritmasında aile öneki olarak kullanılabilir. |

### Ayrıca Bakınız

* class [TtfNameTable](../ttfnametable/)
* namespace [Aspose.Font.TtfTables](../../aspose.font.ttftables/)
* assembly [Aspose.Font](../../)


