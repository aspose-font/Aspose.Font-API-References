---
title: "Enum TtfNameTableNameId"
second_title: "Aspose.Font için .NET API Referansı"
description: "Aspose.Font.TtfNameTableNameId enum. NameId'yi belirtir"
type: docs
weight: 120
url: /tr/nodejs-cpp/enumerations/ttfnametablenameid/
---
## TtfNameTableNameId enumeration

NameId'yi belirtir.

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
|  | UrlVendor | `11` | Yazı Tipi satıcısının URL'si (protokolle birlikte, ör. http://, ftp://). URL'ye gömülü benzersiz bir seri numarası varsa, Yazı Tipi kaydı için kullanılabilir. |
|  | UrlDesigner | `12` | Yazı Tipi tasarımcısının URL'si (protokolle birlikte, ör. http://, ftp://) |
|  | LicenseDescription | `13` | Lisans açıklaması; Yazı Tipinin yasal olarak nasıl kullanılabileceğinin açıklaması veya lisanslı kullanım için farklı örnek senaryolar. Bu alan sade bir dille, hukuki jargon olmadan yazılmalıdır. |
|  | LicenseInfoUrl | `14` | Lisans bilgileri URL'si, ek lisans bilgilerinin bulunabileceği yer. |
|  | PreferredFamily | `16` | `15` Ayrılmış `16` Tercih Edilen Aile (Windows only); Windows'ta, Aile adı Font menüsünde gösterilir; Alt Aile adı Stil adı olarak sunulur. Tarihsel nedenlerle, Font aileleri en fazla dört stil içermiştir, ancak Font tasarımcıları bir aileye dörtten fazla font gruplayabilir. Tercih Edilen Aile ve Tercih Edilen Alt Aile ID'leri, Font tasarımcılarının tercih edilen aile/alt aile gruplamalarını eklemelerini sağlar. Bu ID'ler yalnızca 1 ve 2 ID'lerinden farklıysa bulunur. |
|  | PreferredSubfamily | `17` | Tercih Edilen Alt Aile (Windows only); Windows'ta, Aile adı Font menüsünde gösterilir; Alt Aile adı Stil adı olarak sunulur. Tarihsel nedenlerle, Font aileleri en fazla dört stil içermiştir, ancak Font tasarımcıları bir aileye dörtten fazla font gruplayabilir. Tercih Edilen Aile ve Tercih Edilen Alt Aile ID'leri, Font tasarımcılarının tercih edilen aile/alt aile gruplamalarını eklemelerini sağlar. Bu ID'ler yalnızca 1 ve 2 ID'lerinden farklıysa bulunur. |
|  | CompatibleFull | `18` | Uyumlu Tam (Macintosh only); Macintosh'ta, menü adı Font kaynağı kullanılarak oluşturulur. Bu genellikle Tam Ad ile eşleşir. Font adının Tam Ad'dan farklı görünmesini istiyorsanız, ID 18'de Uyumlu Tam Adı ekleyebilirsiniz. Bu ad Mac OS tarafından kullanılmaz, ancak uygulama geliştiricileri (ör. Adobe) tarafından kullanılabilir. |
|  | SampleText | `19` | Örnek metin. Bu, Font adı olabileceği gibi, tasarımcının Font'un nasıl göründüğünü göstermek için en iyi örnek metin olduğunu düşündüğü herhangi bir metin de olabilir. |
|  | PostScriptCID | `20` | Bir fontta bulunması, nameID 6'nın PostScript font adı içerdiği ve bu adın PostScript yorumlayıcısında fontu çağırmak için \"composefont\" çağrısı ile kullanılmak istendiği anlamına gelir. |
|  | WwsFamilyName | `21` | ID'ler 16 ve 17 için girişler WWS modeline uymadığında, WWS uyumlu bir aile adı sağlamak için kullanılır. |
|  | WwsSubfamilyName | `22` | ID 21 ile birlikte kullanıldığında, bu ID, ID'ler 16 ve 17 için girişler WWS modeline uymadığında yalnızca ağırlık, genişlik ve eğim özelliklerini yansıtan WWS uyumlu bir alt aile adı sağlar. |
|  | LightBackground | `23` | Bu ID, CPAL tablosunun Palet Etiketleri Dizisi'nde kullanılırsa, ilgili renk paletinin beyaz gibi açık bir arka plan üzerinde fontu görüntülerken kullanılmaya uygun olduğunu belirtir. |
|  | DarkBackground | `24` | Bu ID, CPAL tablosunun Palet Etiketleri Dizisi'nde kullanılırsa, ilgili renk paletinin siyah gibi koyu bir arka plan üzerinde fontu görüntülerken kullanılmaya uygun olduğunu belirtir. |
|  | VariationsPostScriptNamePrefix | `25` | Değişken bir fontta mevcutsa, Varyasyon Fontları için PostScript Adı Oluşturma algoritmasında aile öneki olarak kullanılabilir. |

