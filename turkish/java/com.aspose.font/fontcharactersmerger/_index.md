---
title: "FontCharactersMerger"
second_title: "Aspose.Font Java için API Referansı"
description: "Farklı tipteki fontları birleştirme işlevselliğini bildirir."
type: docs
weight: 36
url: /tr/java/com.aspose.font/fontcharactersmerger/
---
**Inheritance:**
java.lang.Object
```
public abstract class FontCharactersMerger
```

Farklı tipteki yazı tiplerini birleştirme işlevselliğini bildirir. Birleştirme işlemi için yazı tipi çifti gerekir. Bu çiftin bir yazı tipi birincil olarak kabul edilir. Bu, ölçümler, kodlama yapısı ve diğerleri gibi son birleştirilmiş yazı tipine ilişkin birçok özelliğin bu birincil yazı tipinden alınacağı anlamına gelir. Çiftin diğer yazı tipi (ikincil) yalnızca son birleştirilmiş yazı tipine glif sağlar.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getPrimaryFont()](#getPrimaryFont--) | Birincil yazı tipini alır. |
| [getSecondaryFont()](#getSecondaryFont--) | İkincil yazı tipini alır. |
| [hashCode()](#hashCode--) |  |
| [mergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, String newFontName)](#mergeFonts-com.aspose.font.GlyphId---com.aspose.font.GlyphId---java.lang.String-) | Geçilen glif listelerine göre yazı tiplerini birleştirir. |
| [mergeFonts(int[] primaryFontCharCodes, int[] secondaryFontCharCodes, String newFontName)](#mergeFonts-int---int---java.lang.String-) | Geçilen karakter kodu listelerine göre yazı tiplerini birleştirir. |
| [mergeFonts(Map<Integer,GlyphId> primaryFontDict, Map<Integer,GlyphId> secondaryFontDict, String newFontName)](#mergeFonts-java.util.Map-java.lang.Integer-com.aspose.font.GlyphId--java.util.Map-java.lang.Integer-com.aspose.font.GlyphId--java.lang.String-) | Bu \_version yöntemi, sonuç yazı tipindeki glifler için karakter kodlarını açıkça ayarlamak istediğiniz durumlar için tasarlanmıştır. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getPrimaryFont() {#getPrimaryFont--}
```
public abstract Font getPrimaryFont()
```


Birincil yazı tipini alır.

**Returns:**
[Font](../../com.aspose.font/font) - The primary font.
### getSecondaryFont() {#getSecondaryFont--}
```
public abstract Font getSecondaryFont()
```


İkincil yazı tipini alır.

**Returns:**
[Font](../../com.aspose.font/font) - The secondary font.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### mergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, String newFontName) {#mergeFonts-com.aspose.font.GlyphId---com.aspose.font.GlyphId---java.lang.String-}
```
public abstract Font mergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, String newFontName)
```


Geçilen glif listelerine göre yazı tiplerini birleştirir. Geçilen her glif için bir karakter kodu arar ve bulunan karakter kodunu ilgili glif ile birlikte yeni sonuç yazı tipine ekler.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| primaryFontGlyphs | [GlyphId\[\]](../../com.aspose.font/glyphid) | Birincil yazı tipinden alınacak gliflerin listesi. |
| secondaryFontGlyphs | [GlyphId\[\]](../../com.aspose.font/glyphid) | İkincil yazı tipinden alınacak gliflerin listesi. |
| newFontName | java.lang.String | Sonuç yazı tipi için istenen ad. |

**Returns:**
[Font](../../com.aspose.font/font) - Merged font
### mergeFonts(int[] primaryFontCharCodes, int[] secondaryFontCharCodes, String newFontName) {#mergeFonts-int---int---java.lang.String-}
```
public abstract Font mergeFonts(int[] primaryFontCharCodes, int[] secondaryFontCharCodes, String newFontName)
```


Geçilen karakter kodu listelerine göre yazı tiplerini birleştirir. İstenen sonuç yazı tipini oluşturmak için, sonuç yazı tipine dahil etmek istediğiniz orijinal yazı tiplerinden sembol kodlarını geçirin. Geçilen kodlarla ilgili glifler otomatik olarak bulunur. Örneğin, ilk yazı tipinden A ve B harflerine ilişkin glifleri ve ikinci yazı tipinden C ve D harflerine ilişkin glifleri dahil etmek istiyorsanız, bu yöntemi şu şekilde çağırın: `mergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")`

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| primaryFontCharCodes | int[] | Birincil yazı tipinden alınacak kodlar. |
| secondaryFontCharCodes | int[] | İkincil yazı tipinden alınacak kodlar. |
| newFontName | java.lang.String | Sonuç yazı tipi için istenen ad. |

**Returns:**
[Font](../../com.aspose.font/font) - Merged font.
### mergeFonts(Map<Integer,GlyphId> primaryFontDict, Map<Integer,GlyphId> secondaryFontDict, String newFontName) {#mergeFonts-java.util.Map-java.lang.Integer-com.aspose.font.GlyphId--java.util.Map-java.lang.Integer-com.aspose.font.GlyphId--java.lang.String-}
```
public abstract Font mergeFonts(Map<Integer,GlyphId> primaryFontDict, Map<Integer,GlyphId> secondaryFontDict, String newFontName)
```


Bu \_version yöntemi, sonuç yazı tipindeki glifler için karakter kodlarını açıkça ayarlamak istediğiniz durumlar için tasarlanmıştır. Sağladığınız glifin kodunun orijinal yazı tipinde bulunması zorunlu değildir. Geçilen kodun amacı, sonuç yazı tipindeki ilgili glif tanımlayıcısı ile ilişkilendirilmesidir. Bu nedenle, sözlük parametresi [kod, glif tanımlayıcısı] ile geçirilen her çiftin işlenme kuralı, yalnızca glif tanımlayıcısının orijinal yazı tipinden alınması ve ardından sonuç yazı tipindeki karşılık gelen kodla bağlanmasıdır. Bu, birinci yazı tipindeki bazı kodların ikinci yazı tipindeki aynı kodlarla çakışması durumunda yardımcı olabilir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| primaryFontDict | java.util.Map<java.lang.Integer,com.aspose.font.GlyphId> | Birincil yazı tipinden gelen [sembol kodu, glif tanımlayıcısı] çiftlerini içeren sözlük. |
| secondaryFontDict | java.util.Map<java.lang.Integer,com.aspose.font.GlyphId> | İkincil yazı tipinden gelen [sembol kodu, glif tanımlayıcısı] çiftlerini içeren sözlük. |
| newFontName | java.lang.String | Sonuç yazı tipi için istenen ad. |

**Returns:**
[Font](../../com.aspose.font/font) - Merged font.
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

