---
title: "Enum TtfNameTableNameId"
second_title: "Aspose.Font için JavaScript aracılığıyla C++"
description: "Aspose.Font.TtfNameTableNameId enum. NameId'yi belirtir."
type: docs
weight: 120
url: /tr/javascript-cpp/enumerations/ttfnametablenameid/
---
## TtfNameTableNameId enumeration

NameId'i belirtir.

```csharp
 enum TtfNameTableNameId
```

### Değerler

| Ad | Değer | Açıklama |
| --- | --- | --- |
|  | CopyrightNotice | `0` | Telif hakkı bildirimi. |
|  | FontFamily | `1` | Yazı Tipi Ailesi. Bu dize, kullanıcının Macintosh platformlarında gördüğü Yazı Tipi ailesi adıdır. |
|  | FontSubfamily | `2` | Yazı Tipi Alt Ailesi. Bu dize, kullanıcının Macintosh platformlarında gördüğü Yazı Tipi ailesidir. |
|  | UniqueFontId | `3` | Benzersiz alt aile tanımlaması (Apple spesifikasyonu). 3 Benzersiz Yazı Tipi tanımlayıcısı (MS spesifikasyonu). |
|  | FullName | `4` | Yazı Tipinin tam adı. |
|  | Version | `5` | İsim tablosunun sürümü. |
|  | PostScriptName | `6` | Yazı Tipinin PostScript adı. Not: Bir Yazı Tipinin yalnızca bir PostScript adı olabilir ve bu ad ASCII olmalıdır. |
|  | TrademarkNotice | `7` | Ticari marka bildirimi. |
|  | ManufacturerName | `8` | Üretici adı. |
|  | DesignerName | `9` | Tasarımcı; yazı tipinin tasarımcısının adı. |
|  | Description | `10` | Açıklama; yazı tipinin açıklaması. Revizyon bilgileri, kullanım önerileri, tarihçe, özellikler vb. içerebilir. |
|  | UrlVendor | `11` | Yazı tipi satıcısının URL'si (protokolle birlikte, ör. http://, ftp://). URL içinde gömülü benzersiz bir seri numarası varsa, yazı tipini kaydetmek için kullanılabilir. |
|  | UrlDesigner | `12` | Yazı tipi tasarımcısının URL'si (protokolle birlikte, ör. http://, ftp://). |
|  | LicenseDescription | `13` | Lisans açıklaması; yazı tipinin yasal olarak nasıl kullanılabileceği veya lisanslı kullanım için farklı örnek senaryoların açıklaması. Bu alan sade bir dille, hukuki jargon olmadan yazılmalıdır. |
|  | LicenseInfoUrl | `14` | Lisans bilgisi URL'si, ek lisans bilgilerini bulabileceğiniz yer. |
|  | PreferredFamily | `16` | `15` Reserved `16` Preferred Family (Windows only); Windows'ta, Aile adı Yazı tipi menüsünde gösterilir; Alt Aile adı Stil adı olarak sunulur. Tarihsel nedenlerle, Yazı tipi aileleri en fazla dört stil içerir, ancak Yazı tipi tasarımcıları dörtten fazla yazı tipini tek bir ailede gruplayabilir. Preferred Family ve Preferred Subfamily kimlikleri, tasarımcılara tercih edilen aile/alt aile gruplamalarını ekleme imkanı verir. Bu kimlikler yalnızca 1 ve 2 numaralı kimliklerden farklıysa bulunur. |
|  | PreferredSubfamily | `17` | Preferred Subfamily (Windows only); Windows'ta, Aile adı Yazı tipi menüsünde gösterilir; Alt Aile adı Stil adı olarak sunulur. Tarihsel nedenlerle, Yazı tipi aileleri en fazla dört stil içerir, ancak Yazı tipi tasarımcıları dörtten fazla yazı tipini tek bir ailede gruplayabilir. Preferred Family ve Preferred Subfamily kimlikleri, tasarımcılara tercih edilen aile/alt aile gruplamalarını ekleme imkanı verir. Bu kimlikler yalnızca 1 ve 2 numaralı kimliklerden farklıysa bulunur. |
|  | CompatibleFull | `18` | Compatible Full (Macintosh only); Macintosh'ta, menü adı Yazı tipi kaynağı kullanılarak oluşturulur. Bu genellikle Tam Ad ile eşleşir. Yazı tipinin adının Tam Ad'dan farklı görünmesini istiyorsanız, ID 18'de Compatible Full Name'i ekleyebilirsiniz. Bu ad Mac OS tarafından kullanılmaz, ancak uygulama geliştiricileri (ör. Adobe) tarafından kullanılabilir. |
|  | SampleText | `19` | Örnek metin. Bu, Yazı tipi adı veya tasarımcının Yazı tipinin nasıl göründüğünü göstermek için en iyi örnek metin olduğunu düşündüğü herhangi bir metin olabilir. |
|  | PostScriptCID | `20` | Bir yazı tipinde bulunması, nameID 6'nın PostScript yazı tipi adını tuttuğu ve bu adın bir PostScript yorumlayıcısında yazı tipini çağırmak için "composefont" çağrısı ile kullanılmak üzere tasarlandığı anlamına gelir. |
|  | WwsFamilyName | `21` | WWS modeline uymayan ID 16 ve 17 girdileri durumunda WWS uyumlu bir aile adı sağlamak için kullanılır. |
|  | WwsSubfamilyName | `22` | ID 21 ile birlikte kullanıldığında, bu kimlik ID 16 ve 17 girdileri WWS modeline uymadığında yalnızca ağırlık, genişlik ve eğim özelliklerini yansıtan WWS uyumlu bir alt aile adı sağlar. |
|  | LightBackground | `23` | Bu kimlik, CPAL tablosunun Palette Labels Array'inde kullanılırsa, CPAL tablosundaki ilgili renk paletinin beyaz gibi açık bir arka plan üzerinde yazı tipini görüntülerken kullanılmaya uygun olduğunu belirtir. |
|  | DarkBackground | `24` | Bu kimlik, CPAL tablosunun Palette Labels Array'inde kullanılırsa, CPAL tablosundaki ilgili renk paletinin siyah gibi koyu bir arka plan üzerinde yazı tipini görüntülerken kullanılmaya uygun olduğunu belirtir. |
|  | VariationsPostScriptNamePrefix | `25` | Değişken bir yazı tipinde mevcutsa, Variation Fonts algoritması için PostScript Adı Oluşturma sürecinde aile öneki olarak kullanılabilir. |

