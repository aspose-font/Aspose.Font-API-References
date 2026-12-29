---
title: "TtfEncoding"
second_title: "Aspose.Font Java için API Referansı"
description: "TTF Yazı Tipi kodlamasını temsil eder."
type: docs
weight: 100
url: /tr/java/com.aspose.font/ttfencoding/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.font.IFontEncoding](../../com.aspose.font/ifontencoding)
```
public class TtfEncoding implements IFontEncoding
```

TTF Yazı Tipi kodlamasını temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [decodeToGid(long unicode)](#decodeToGid-long-) | TTF Yazı tipinin DecodeToGlyphId uygulaması unicode tablosunu bulur ve unicode karakteri için glif kimliğini döndürür. |
| [decodeToGidParameterized(IEncodingParameters parameters, long charCode)](#decodeToGidParameterized-com.aspose.font.IEncodingParameters-long-) | Parametrik \_version, belirli bir CMap tablosu (unicode değil) kullanılmasını sağlar. |
| [encode(long gid, long charCode)](#encode-long-long-) | Glifi kodlar. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [gidToUnicode(GlyphId glyphId)](#gidToUnicode-com.aspose.font.GlyphId-) | Glif kimliğini unicode'a çözer. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [unicodeToGid(long unicode)](#unicodeToGid-long-) | Bir unicode'ı çözer ve glif kimliğini döndürür. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### decodeToGid(long unicode) {#decodeToGid-long-}
```
public GlyphId decodeToGid(long unicode)
```


TTF Yazı tipinin DecodeToGlyphId uygulaması unicode tablosunu bulur ve unicode karakteri için glif kimliğini döndürür. Glif kimliği, yazı tipi türüne bağlı olarak benzersiz bir sayıdır. Örneğin: Type1'in kimliği bir glif adıdır ve ( GlyphStringId ) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ( GlyphUInt32Id ) sınıfının bir örneğidir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| unicode | long | Glif tanımlayıcısını almak için karakter kodu. |

**Returns:**
[GlyphId](../../com.aspose.font/glyphid) - Glyph identifier related to character code passed.
### decodeToGidParameterized(IEncodingParameters parameters, long charCode) {#decodeToGidParameterized-com.aspose.font.IEncodingParameters-long-}
```
public GlyphId decodeToGidParameterized(IEncodingParameters parameters, long charCode)
```


Parametrik \_version, belirli bir CMap tablosu (unicode değil) kullanılmasını sağlar.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| parameters | [IEncodingParameters](../../com.aspose.font/iencodingparameters) | IEncodingParameters arayüzünün uygulanması. |
| charCode | long | glif tanımlayıcısını almak için karakter kodu. |

**Returns:**
[GlyphId](../../com.aspose.font/glyphid) - Glyph identifier related to character code passed.
### encode(long gid, long charCode) {#encode-long-long-}
```
public void encode(long gid, long charCode)
```


Glifi kodlar. TTF Yazı tipleri için karakter kodu unicode'dır.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| gid | long | Glyph tanımlayıcısı. |
| charCode | long | Karakter kodu. |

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
### gidToUnicode(GlyphId glyphId) {#gidToUnicode-com.aspose.font.GlyphId-}
```
public long gidToUnicode(GlyphId glyphId)
```


Glif kimliğini unicode'a çözer. Glif kimliği, yazı tipi türüne bağlı olarak benzersiz bir sayıdır. Örneğin: Type1'in kimliği bir glif adıdır ve ( GlyphStringId ) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ( GlyphUInt32Id ) sınıfının bir örneğidir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Çözülmesi gereken sembolün glif tanımlayıcısı. |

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


Bir unicode'ı çözer ve glif kimliğini döndürür.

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

