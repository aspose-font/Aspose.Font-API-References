---
title: "NameId"
second_title: "Aspose.Font Java için API Referansı"
description: "NameId sayımını temsil eder."
type: docs
weight: 70
url: /tr/java/com.aspose.font/nameid/
---
**Inheritance:**
java.lang.Object
```
public final class NameId
```

NameId sayımını temsil eder.
## Alanlar

| Alan | Açıklama |
| --- | --- |
| [CompatibleFull](#CompatibleFull) | 18 Compatible Full (yalnızca Macintosh); Macintosh'ta, menü adı Font kaynağı kullanılarak oluşturulur. |
| [CopyrightNotice](#CopyrightNotice) | 0 Telif hakkı bildirimi. |
| [DarkBackground](#DarkBackground) | Bu kimlik, CPAL tablosunun\u2019s Palette Labels Array'inde kullanılırsa, CPAL tablosundaki ilgili renk paletinin, fontu siyah gibi koyu bir arka plan üzerinde gösterirken kullanılması için uygun olduğunu belirtir. |
| [Description](#Description) | 10 Açıklama; tipografinin açıklaması. |
| [DesignerName](#DesignerName) | 9 Tasarımcı; yazı tipinin tasarımcısının adı. |
| [FontFamily](#FontFamily) | 1 Yazı Tipi Ailesi. |
| [FontSubfamily](#FontSubfamily) | 2 Yazı Tipi Alt Ailesi. |
| [FullName](#FullName) | 4 Yazı Tipinin Tam Adı. |
| [LicenseDescription](#LicenseDescription) | 13 Lisans açıklaması; Yazı Tipinin yasal olarak nasıl kullanılabileceğinin açıklaması veya lisanslı kullanım için farklı örnek senaryolar. |
| [LicenseInfoUrl](#LicenseInfoUrl) | 14 Lisans bilgisi URL'si, ek lisans bilgilerini bulabileceğiniz yer. |
| [LightBackground](#LightBackground) | Bu kimlik, CPAL tablosunun Palette Labels Array\\u2019s içinde kullanılırsa, ilgili renk paletinin beyaz gibi açık bir arka plan üzerinde yazı tipini görüntülerken kullanılmasının uygun olduğunu belirtir. |
| [ManufacturerName](#ManufacturerName) | 8 Üretici adı. |
| [PostScriptCID](#PostScriptCID) | Bir yazı tipinde bulunması, nameID 6'nın bir PostScript yazı tipi adı tuttuğu ve bu adın PostScript yorumlayıcısında yazı tipini çağırmak için \u201ccomposefont\u201d çağrısı ile kullanılmak istendiği anlamına gelir. |
| [PostScriptName](#PostScriptName) | 6 Yazı Tipinin PostScript adı. |
| [PreferredFamily](#PreferredFamily) | 15 Ayrılmış 16 Tercih Edilen Aile (yalnızca Windows); Windows'ta, Aile adı Yazı Tipi menüsünde gösterilir; Alt aile adı Stil adı olarak sunulur. |
| [PreferredSubfamily](#PreferredSubfamily) | 17 Tercih Edilen Alt Aile (yalnızca Windows); Windows'ta, Aile adı Yazı Tipi menüsünde gösterilir; Alt aile adı Stil adı olarak sunulur. |
| [SampleText](#SampleText) | 19 Örnek metin. |
| [TrademarkNotice](#TrademarkNotice) | 7 Ticari marka bildirimi. |
| [UniqueFontId](#UniqueFontId) | 3 Apple spesifikasyonu: Benzersiz alt aile kimliği. 3 MS spesifikasyonu: Benzersiz yazı tipi tanımlayıcısı. |
| [UrlDesigner](#UrlDesigner) | 12 Yazı Tipi tasarımcısının URL'si (protokolle birlikte, ör. http://, ftp://). |
| [UrlVendor](#UrlVendor) | 11 Yazı Tipi satıcısının URL'si (protokolle birlikte, ör. http://, ftp://). |
| [VariationsPostScriptNamePrefix](#VariationsPostScriptNamePrefix) | Değişken bir yazı tipinde mevcutsa, Varyasyon Yazı Tipleri algoritması için PostScript Adı Oluşturma işleminde aile öneki olarak kullanılabilir. |
| [Version](#Version) | 5 İsim tablosunun sürümü. |
| [WwsFamilyName](#WwsFamilyName) | ID'ler 16 ve 17 için girişler WWS modeline uymadığında WWS uyumlu bir aile adı sağlamak için kullanılır. |
| [WwsSubfamilyName](#WwsSubfamilyName) | ID 21 ile birlikte kullanıldığında, bu kimlik ID'ler 16 ve 17 için girişler WWS modeline uymadığında yalnızca ağırlık, genişlik ve eğim özelliklerini yansıtan WWS uyumlu bir alt aile adı sağlar. |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [fromId(int id)](#fromId-int-) | Bir tamsayı değerinden bir isim kimliği oluşturur. |
| [getClass()](#getClass--) |  |
| [getId()](#getId--) | Tam sayı değerini al. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CompatibleFull {#CompatibleFull}
```
public static final NameId CompatibleFull
```


18 Uyumluluk Tam (yalnızca Macintosh); Macintosh'ta, menü adı Yazı Tipi kaynağı kullanılarak oluşturulur. Bu genellikle Tam Ad ile eşleşir. Yazı Tipi adının Tam Ad'dan farklı görünmesini istiyorsanız, ID 18'de Uyumluluk Tam Adını ekleyebilirsiniz. Bu ad Mac OS tarafından kullanılmaz, ancak uygulama geliştiricileri (ör. Adobe) tarafından kullanılabilir.

### CopyrightNotice {#CopyrightNotice}
```
public static final NameId CopyrightNotice
```


0 Telif hakkı bildirimi.

### DarkBackground {#DarkBackground}
```
public static final NameId DarkBackground
```


Bu kimlik, CPAL tablosunun\u2019s Palette Labels Array'inde kullanılırsa, CPAL tablosundaki ilgili renk paletinin, fontu siyah gibi koyu bir arka plan üzerinde gösterirken kullanılması için uygun olduğunu belirtir.

### Description {#Description}
```
public static final NameId Description
```


10 Açıklama; yazı tipinin açıklaması. Revizyon bilgileri, kullanım önerileri, tarihçe, özellikler vb. içerebilir.

### DesignerName {#DesignerName}
```
public static final NameId DesignerName
```


9 Tasarımcı; yazı tipinin tasarımcısının adı.

### FontFamily {#FontFamily}
```
public static final NameId FontFamily
```


1 Yazı Tipi Ailesi. Bu dize, kullanıcının Macintosh platformlarında gördüğü Yazı Tipi aile adıdır.

### FontSubfamily {#FontSubfamily}
```
public static final NameId FontSubfamily
```


2 Font Alt Ailesi. Bu dize, kullanıcının Macintosh platformlarında gördüğü Font ailesidir.

### FullName {#FullName}
```
public static final NameId FullName
```


4 Yazı Tipinin Tam Adı.

### LicenseDescription {#LicenseDescription}
```
public static final NameId LicenseDescription
```


13 Lisans açıklaması; Font'un yasal olarak nasıl kullanılabileceğinin açıklaması veya lisanslı kullanım için farklı örnek senaryolar. Bu alan sade bir dille yazılmalı, hukuki jargon kullanılmamalıdır.

### LicenseInfoUrl {#LicenseInfoUrl}
```
public static final NameId LicenseInfoUrl
```


14 Lisans bilgisi URL'si, ek lisans bilgilerini bulabileceğiniz yer.

### LightBackground {#LightBackground}
```
public static final NameId LightBackground
```


Bu kimlik, CPAL tablosunun Palette Labels Array\\u2019s içinde kullanılırsa, ilgili renk paletinin beyaz gibi açık bir arka plan üzerinde yazı tipini görüntülerken kullanılmasının uygun olduğunu belirtir.

### ManufacturerName {#ManufacturerName}
```
public static final NameId ManufacturerName
```


8 Üretici adı.

### PostScriptCID {#PostScriptCID}
```
public static final NameId PostScriptCID
```


Bir yazı tipinde bulunması, nameID 6'nın bir PostScript yazı tipi adı tuttuğu ve bu adın PostScript yorumlayıcısında yazı tipini çağırmak için \u201ccomposefont\u201d çağrısı ile kullanılmak istendiği anlamına gelir.

### PostScriptName {#PostScriptName}
```
public static final NameId PostScriptName
```


6 Font'un PostScript adı. Not: Bir Font yalnızca bir PostScript adına sahip olabilir ve bu ad ASCII olmalıdır.

### PreferredFamily {#PreferredFamily}
```
public static final NameId PreferredFamily
```


15 Reserved 16 Tercih Edilen Aile (yalnızca Windows); Windows'ta, Aile adı Font menüsünde görüntülenir; Alt Aile adı Stil adı olarak sunulur. Tarihsel nedenlerle, Font aileleri en fazla dört stil içerecek şekilde sınırlıydı, ancak font tasarımcıları dörtten fazla fontu tek bir ailede gruplayabilir. Tercih Edilen Aile ve Tercih Edilen Alt Aile kimlikleri, font tasarımcılarının tercih edilen aile/alt aile gruplamalarını eklemelerini sağlar. Bu kimlikler yalnızca 1 ve 2 numaralı kimliklerden farklı olduklarında bulunur.

### PreferredSubfamily {#PreferredSubfamily}
```
public static final NameId PreferredSubfamily
```


17 Tercih Edilen Alt Aile (yalnızca Windows); Windows'ta, Aile adı Font menüsünde görüntülenir; Alt Aile adı Stil adı olarak sunulur. Tarihsel nedenlerle, Font aileleri en fazla dört stil içerecek şekilde sınırlıydı, ancak font tasarımcıları dörtten fazla fontu tek bir ailede gruplayabilir. Tercih Edilen Aile ve Tercih Edilen Alt Aile kimlikleri, font tasarımcılarının tercih edilen aile/alt aile gruplamalarını eklemelerini sağlar. Bu kimlikler yalnızca 1 ve 2 numaralı kimliklerden farklı olduklarında bulunur.

### SampleText {#SampleText}
```
public static final NameId SampleText
```


19 Örnek metin. Bu, Font adı olabileceği gibi tasarımcının fontun nasıl göründüğünü göstermek için en iyi örnek metin olduğunu düşündüğü herhangi bir metin de olabilir.

### TrademarkNotice {#TrademarkNotice}
```
public static final NameId TrademarkNotice
```


7 Ticari marka bildirimi.

### UniqueFontId {#UniqueFontId}
```
public static final NameId UniqueFontId
```


3 Apple spesifikasyonu: Benzersiz alt aile kimliği. 3 MS spesifikasyonu: Benzersiz yazı tipi tanımlayıcısı.

### UrlDesigner {#UrlDesigner}
```
public static final NameId UrlDesigner
```


12 Yazı Tipi tasarımcısının URL'si (protokolle birlikte, ör. http://, ftp://).

### UrlVendor {#UrlVendor}
```
public static final NameId UrlVendor
```


11 Font satıcısının URL'si (protokol ile, ör. http://, ftp://). URL içinde benzersiz bir seri numarası gömülü ise, Font'u kaydetmek için kullanılabilir.

### VariationsPostScriptNamePrefix {#VariationsPostScriptNamePrefix}
```
public static final NameId VariationsPostScriptNamePrefix
```


Değişken bir yazı tipinde mevcutsa, Varyasyon Yazı Tipleri algoritması için PostScript Adı Oluşturma işleminde aile öneki olarak kullanılabilir.

### Version {#Version}
```
public static final NameId Version
```


5 İsim tablosunun sürümü.

### WwsFamilyName {#WwsFamilyName}
```
public static final NameId WwsFamilyName
```


ID'ler 16 ve 17 için girişler WWS modeline uymadığında WWS uyumlu bir aile adı sağlamak için kullanılır.

### WwsSubfamilyName {#WwsSubfamilyName}
```
public static final NameId WwsSubfamilyName
```


ID 21 ile birlikte kullanıldığında, bu kimlik ID'ler 16 ve 17 için girişler WWS modeline uymadığında yalnızca ağırlık, genişlik ve eğim özelliklerini yansıtan WWS uyumlu bir alt aile adı sağlar.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### fromId(int id) {#fromId-int-}
```
public static NameId fromId(int id)
```


Bir tamsayı değerinden bir isim kimliği oluşturur.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| id | int | Bir tamsayı değeri. |

**Returns:**
[NameId](../../com.aspose.font/nameid) - The name id.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getId() {#getId--}
```
public int getId()
```


Tam sayı değerini al.

**Returns:**
int - Tam sayı değeri.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### toString() {#toString--}
```
public String toString()
```




**Returns:**
java.lang.String
### wait() {#wait--}
```
public final void wait()
```




### wait(long arg0) {#wait-long-}
```
public final native void wait(long arg0)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

