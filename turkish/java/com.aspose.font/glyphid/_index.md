---
title: "GlyphId"
second_title: "Aspose.Font Java için API Referansı"
description: "Yazı tipinde mevcut olan glif kimliklerini temsil eder."
type: docs
weight: 52
url: /tr/java/com.aspose.font/glyphid/
---
**Inheritance:**
java.lang.Object
```
public abstract class GlyphId
```

Yazı tipinde mevcut olan glif kimliklerini temsil eder. Glif kimliği, glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in kimliği bir glif adıdır ve ( GlyphStringId ) sınıfının bir örneğidir. TTF'nin kimliği bir int indekstir ve ( GlyphUInt32Id ) sınıfının bir örneğidir.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object obj)](#equals-java.lang.Object-) | İki glif kimliği eşit değilse true döndürür. |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) | Nesnenin hashcode değerini döndürür. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [op_Equality(GlyphId obj1, Object obj2)](#op-Equality-com.aspose.font.GlyphId-java.lang.Object-) | İki glif kimliği eşitse true döndürür. |
| [op_Inequality(GlyphId obj1, Object obj2)](#op-Inequality-com.aspose.font.GlyphId-java.lang.Object-) | İki glif kimliği eşit değilse true döndürür. |
| [toGlyphStringId()](#toGlyphStringId--) | GlyphStringId'ye sanal dönüşüm. |
| [toGlyphUInt32Id()](#toGlyphUInt32Id--) | GlyphUInt32Id'ye sanal dönüştürme. |
| [toString()](#toString--) | Glyph kimliğinin dize temsilini döndürür. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### equals(Object obj) {#equals-java.lang.Object-}
```
public boolean equals(Object obj)
```


İki glif kimliği eşit değilse true döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj | java.lang.Object | Karşılaştırılacak glyph tanımlayıcısı. |

**Returns:**
boolean - Karşılaştırma sonucu.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### hashCode() {#hashCode--}
```
public abstract int hashCode()
```


Nesnenin hashcode değerini döndürür.

**Returns:**
int - Nesnenin hash kodu.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### op_Equality(GlyphId obj1, Object obj2) {#op-Equality-com.aspose.font.GlyphId-java.lang.Object-}
```
public static boolean op_Equality(GlyphId obj1, Object obj2)
```


İki glif kimliği eşitse true döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj1 | [GlyphId](../../com.aspose.font/glyphid) | Karşılaştırılacak ilk glif tanımlayıcısı. |
| obj2 | java.lang.Object | Karşılaştırılacak ikinci glif tanımlayıcısı. |

**Returns:**
boolean - Karşılaştırma sonucu.
### op_Inequality(GlyphId obj1, Object obj2) {#op-Inequality-com.aspose.font.GlyphId-java.lang.Object-}
```
public static boolean op_Inequality(GlyphId obj1, Object obj2)
```


İki glif kimliği eşit değilse true döndürür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| obj1 | [GlyphId](../../com.aspose.font/glyphid) | Karşılaştırılacak ilk glif tanımlayıcısı. |
| obj2 | java.lang.Object | Karşılaştırılacak ikinci glif tanımlayıcısı. |

**Returns:**
boolean - Karşılaştırma sonucu.
### toGlyphStringId() {#toGlyphStringId--}
```
public GlyphStringId toGlyphStringId()
```


GlyphStringId'ye sanal dönüşüm. GlyphStringId, örnek döndürmek için geçersiz kılar.

**Returns:**
[GlyphStringId](../../com.aspose.font/glyphstringid) - null
### toGlyphUInt32Id() {#toGlyphUInt32Id--}
```
public GlyphUInt32Id toGlyphUInt32Id()
```


GlyphUInt32Id'ye sanal dönüştürme. GlyphUInt32Id, örnek döndürmek için geçersiz kılar.

**Returns:**
[GlyphUInt32Id](../../com.aspose.font/glyphuint32id) - null
### toString() {#toString--}
```
public abstract String toString()
```


Glyph kimliğinin dize temsilini döndürür.

**Returns:**
java.lang.String - glif tanımlayıcısı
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

