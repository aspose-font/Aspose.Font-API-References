---
title: "CffEncoding"
second_title: "Aspose.Font Java için API Referansı"
description: "CFF _font kodlamasını temsil eder."
type: docs
weight: 18
url: /tr/java/com.aspose.font/cffencoding/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.font.IFontEncoding](../../com.aspose.font/ifontencoding), [com.aspose.font.ISupportsNameAddressing](../../com.aspose.font/isupportsnameaddressing)
```
public class CffEncoding implements IFontEncoding, ISupportsNameAddressing
```

CFF \_font kodlamasını temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [decodeToGid(long charCode)](#decodeToGid-long-) | Geçilen charCode için Gid alır. |
| [decodeToGidParameterized(IEncodingParameters parameters, long charCode)](#decodeToGidParameterized-com.aspose.font.IEncodingParameters-long-) | Parametreli decode yöntemi. |
| [encode(long gid, long charCode)](#encode-long-long-) | Glifi kodlar. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getNameToCharCodeIndex()](#getNameToCharCodeIndex--) | İsimden karakter kodu kodlaması haritasını döndürür. |
| [getNameToGidIndex()](#getNameToGidIndex--) | İsimden karakter kodu kodlaması haritasını döndürür. |
| [getNameToSidIndex()](#getNameToSidIndex--) | İsimden karakter kodu kodlaması haritasını döndürür. |
| [getSidName(int sid)](#getSidName-int-) | Belirtilen SID için adı alır. |
| [gidToUnicode(GlyphId gid)](#gidToUnicode-com.aspose.font.GlyphId-) | Gid'yi unicode'a çözer. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [unicodeToGid(long unicode)](#unicodeToGid-long-) | Bir unicode'ı çözer ve glif kimliğini döndürür. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### decodeToGid(long charCode) {#decodeToGid-long-}
```
public GlyphId decodeToGid(long charCode)
```


Geçilen charCode için Gid alır. Bu yöntem CFF CIDFonts için tasarlanmıştır; burada charCode geçerli bir CID değeri olmalıdır. Glyph id, bir glif için benzersiz bir sayıdır ve \_font tipine bağlıdır. CFF Font glyph id, ( GlyphStringId ) sınıfının bir örneği ya da ( GlyphUInt32Id ) sınıfının bir örneği olabilir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| charCode | long | Glyph tanımlayıcısını almak için karakter kodu (CID). |

**Returns:**
[GlyphId](../../com.aspose.font/glyphid) - Glyph identifier related to CID passed.
### decodeToGidParameterized(IEncodingParameters parameters, long charCode) {#decodeToGidParameterized-com.aspose.font.IEncodingParameters-long-}
```
public GlyphId decodeToGidParameterized(IEncodingParameters parameters, long charCode)
```


Parametreli çözümleme yöntemi. CFF Font tipi için desteklenmez.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| parameters | [IEncodingParameters](../../com.aspose.font/iencodingparameters) | IEncodingParameters arayüzünün uygulanması. |
| charCode | long | Glif tanımlayıcısını almak için karakter kodu. |

**Returns:**
[GlyphId](../../com.aspose.font/glyphid) - Glyph identifier related to charCode passed.
### encode(long gid, long charCode) {#encode-long-long-}
```
public void encode(long gid, long charCode)
```


Glifi kodlar. CFF Font tipleri için desteklenmez.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| gid | long | Glyph id |
| charCode | long | Glyph id ile ilişkili CharCode. |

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getNameToCharCodeIndex() {#getNameToCharCodeIndex--}
```
public NameToCodeMap getNameToCharCodeIndex()
```


İsim ile karakter kodu kodlama haritasını döndürür. Not: karakter kodu unicode değildir. Karakter kodu, Font kodlamasındaki "tablo" içinde bir karakter indeksidir.

**Returns:**
[NameToCodeMap](../../com.aspose.font/nametocodemap) - Name to character code encoding map.
### getNameToGidIndex() {#getNameToGidIndex--}
```
public NameToCodeMap getNameToGidIndex()
```


İsim ile karakter kodu kodlama haritasını döndürür. Not: karakter kodu unicode değildir. Karakter kodu, Font kodlamasındaki "tablo" içinde bir karakter indeksidir.

**Returns:**
[NameToCodeMap](../../com.aspose.font/nametocodemap) - Name to character code encoding map.
### getNameToSidIndex() {#getNameToSidIndex--}
```
public NameToCodeMap getNameToSidIndex()
```


İsim ile karakter kodu kodlama haritasını döndürür. Not: karakter kodu unicode değildir. Karakter kodu, Font kodlamasındaki "tablo" içinde bir karakter indeksidir.

**Returns:**
[NameToCodeMap](../../com.aspose.font/nametocodemap) - Name to character code encoding map.
### getSidName(int sid) {#getSidName-int-}
```
public String getSidName(int sid)
```


Belirtilen SID için adı alır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| sid | int | Dize tanımlayıcısı. |

**Returns:**
java.lang.String - Bulunursa String INDEX'ten ad.
### gidToUnicode(GlyphId gid) {#gidToUnicode-com.aspose.font.GlyphId-}
```
public long gidToUnicode(GlyphId gid)
```


Gid'yi unicode'a çözer. Glyph id, bir glif için benzersiz bir sayıdır ve \_font tipine bağlıdır. CFF Font glyph id, ( GlyphStringId ) sınıfının bir örneği ya da ( GlyphUInt32Id ) sınıfının bir örneği olabilir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| gid | [GlyphId](../../com.aspose.font/glyphid) | Çözülmesi gereken sembolün glif tanımlayıcısı. |

**Returns:**
long - Geçilen glyph id ile ilgili Unicode değeri.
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
### unicodeToGid(long unicode) {#unicodeToGid-long-}
```
public GlyphId unicodeToGid(long unicode)
```


Bir unicode'ı çözer ve glyph id döndürür. Glyph id, bir glif için benzersiz bir sayıdır ve \_font tipine bağlıdır. CFF Font glyph id, ( GlyphStringId ) sınıfının bir örneği ya da ( GlyphUInt32Id ) sınıfının bir örneği olabilir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| unicode | long | Glyph tanımlayıcısını almak için Unicode. |

**Returns:**
[GlyphId](../../com.aspose.font/glyphid) - Glyph identifier related to unicode passed.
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

