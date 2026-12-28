---
title: "Type1Encoding"
second_title: "Aspose.Font Java için API Referansı"
description: "Type1 Yazı Tipi kodlamasını temsil eder."
type: docs
weight: 125
url: /tr/java/com.aspose.font/type1encoding/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.font.IFontEncoding](../../com.aspose.font/ifontencoding), [com.aspose.font.ISupportsNameAddressing](../../com.aspose.font/isupportsnameaddressing)
```
public class Type1Encoding implements IFontEncoding, ISupportsNameAddressing
```

Type1 Yazı Tipi kodlamasını temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [decodeToGid(long charCode)](#decodeToGid-long-) | Gid'yi unicode'a çözer. |
| [decodeToGidParameterized(IEncodingParameters parameters, long charCode)](#decodeToGidParameterized-com.aspose.font.IEncodingParameters-long-) | Parametreli decode yöntemi. |
| [encode(long gid, long charCode)](#encode-long-long-) | Glifi kodlar. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getNameToCharCodeIndex()](#getNameToCharCodeIndex--) | İsimden karakter kodu kodlaması haritasını döndürür. |
| [gidToUnicode(GlyphId gid)](#gidToUnicode-com.aspose.font.GlyphId-) | Gid'yi Unicode'a çözer. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [unicodeToGid(long unicode)](#unicodeToGid-long-) | Unicode için GlyphId döndürür. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### decodeToGid(long charCode) {#decodeToGid-long-}
```
public GlyphId decodeToGid(long charCode)
```


Gid'yi unicode'a çözer. Glyph id, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in id'si bir glif adıdır, ( GlyphStringId ) sınıfının bir örneğidir. TTF'in id'si bir int indeksidir, ( GlyphUInt32Id ) sınıfının bir örneğidir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| charCode | long | Glif tanımlayıcısını almak için karakter kodu. |

**Returns:**
[GlyphId](../../com.aspose.font/glyphid) - Glyph identifier related to character code passed.
### decodeToGidParameterized(IEncodingParameters parameters, long charCode) {#decodeToGidParameterized-com.aspose.font.IEncodingParameters-long-}
```
public GlyphId decodeToGidParameterized(IEncodingParameters parameters, long charCode)
```


Parametreli decode yöntemi. Type1 Font türü için desteklenmez.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| parameters | [IEncodingParameters](../../com.aspose.font/iencodingparameters) | Type1 Font türü için desteklenmez. |
| charCode | long | Type1 Font türü için desteklenmez. |

**Returns:**
[GlyphId](../../com.aspose.font/glyphid) - Not supported for Type1 Font type.
### encode(long gid, long charCode) {#encode-long-long-}
```
public void encode(long gid, long charCode)
```


Glifi kodlar. TTF Fontları için karakter kodu unicode'dur. Type1 Font türleri için desteklenmez.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| gid | long | Glyph kimliği. |
| charCode | long | Glyph id ile ilişkili karakter kodu. |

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


İsimden karakter kodu kodlaması haritasını döndürür. Not: Karakter kodu bir unicode değildir. Karakter kodu, Font kodlaması "tablosu"ndaki bir karakter indeksidir.

**Returns:**
[NameToCodeMap](../../com.aspose.font/nametocodemap) - Name to character code encoding map.
### gidToUnicode(GlyphId gid) {#gidToUnicode-com.aspose.font.GlyphId-}
```
public long gidToUnicode(GlyphId gid)
```


Gid'yi Unicode'a çözer. Glyph id, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in id'si bir glif adıdır, ( GlyphStringId ) sınıfının bir örneğidir. TTF'in id'si bir int indeksidir, ( GlyphUInt32Id ) sınıfının bir örneğidir.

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


Unicode için GlyphId döndürür. Veya font, Unicode için glif içermiyorsa notdef döndürür. Glyph id, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in id'si bir glif adıdır, ( GlyphStringId ) sınıfının bir örneğidir. TTF'in id'si bir int indeksidir, ( GlyphUInt32Id ) sınıfının bir örneğidir.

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

