---
title: "RenderingUtils"
second_title: "Aspose.Font Java için API Referansı"
description: "Renderleme için yardımcı yöntemler sağlar."
type: docs
weight: 80
url: /tr/java/com.aspose.font/renderingutils/
---
**Inheritance:**
java.lang.Object
```
public class RenderingUtils
```

Renderleme için yardımcı yöntemler sağlar.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [drawText(Font font, GlyphId[] glyphIds, double fontSize)](#drawText-com.aspose.font.Font-com.aspose.font.GlyphId---double-) | BitMap'te metin renderleme. |
| [drawText(Font font, GlyphId[] glyphIds, double fontSize, RenderingUtils.LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth)](#drawText-com.aspose.font.Font-com.aspose.font.GlyphId---double-com.aspose.font.RenderingUtils.LineSpacingType-int-int-) | BitMap'te metin renderleme. |
| [drawText(Font font, String text, double fontSize)](#drawText-com.aspose.font.Font-java.lang.String-double-) | BitMap'te metin renderleme. |
| [drawText(Font font, String text, double fontSize, RenderingUtils.LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth)](#drawText-com.aspose.font.Font-java.lang.String-double-com.aspose.font.RenderingUtils.LineSpacingType-int-int-) | BitMap'te metin renderleme. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### drawText(Font font, GlyphId[] glyphIds, double fontSize) {#drawText-com.aspose.font.Font-com.aspose.font.GlyphId---double-}
```
public static InputStream drawText(Font font, GlyphId[] glyphIds, double fontSize)
```


BitMap'te metin renderleme. Sonucu PNG formatında bayt akışı olarak döndür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | [Font](../../com.aspose.font/font) | Yazı tipi |
| glyphIds | [GlyphId\[\]](../../com.aspose.font/glyphid) | Glif tanımlayıcılarının dizisi olarak temsil edilen metin |
| fontSize | double | Yazı tipi boyutu |

**Returns:**
java.io.InputStream - PNG formatındaki görüntü, bayt akışı olarak
### drawText(Font font, GlyphId[] glyphIds, double fontSize, RenderingUtils.LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth) {#drawText-com.aspose.font.Font-com.aspose.font.GlyphId---double-com.aspose.font.RenderingUtils.LineSpacingType-int-int-}
```
public static InputStream drawText(Font font, GlyphId[] glyphIds, double fontSize, RenderingUtils.LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth)
```


BitMap'te metin renderleme. Sonucu PNG formatında bayt akışı olarak döndür.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | [Font](../../com.aspose.font/font) | Yazı tipi |
| glyphIds | [GlyphId\[\]](../../com.aspose.font/glyphid) | Glif tanımlayıcılarının dizisi olarak temsil edilen metin |
| fontSize | double | Yazı tipi boyutu |
| lineSpacingType | [LineSpacingType](../../com.aspose.font/linespacingtype) | Satır aralığı türü. Piksel sayısı veya yazı tipi yüksekliğinin yüzdesi |
| lineSpacingValue | int | Satır aralığının değeri |
| maxWidth | int | Görüntü için piksel cinsinden maksimum genişlik |

**Returns:**
java.io.InputStream - PNG formatındaki görüntü, bayt akışı olarak
### drawText(Font font, String text, double fontSize) {#drawText-com.aspose.font.Font-java.lang.String-double-}
```
public static InputStream drawText(Font font, String text, double fontSize)
```


BitMap'te metin renderleme.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | [Font](../../com.aspose.font/font) | Yazı tipi. |
| text | java.lang.String | Metin. |
| fontSize | double | Yazı tipi boyutu. |

**Returns:**
java.io.InputStream - Metin içeren PNG görüntüsü, bayt akışı olarak.
### drawText(Font font, String text, double fontSize, RenderingUtils.LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth) {#drawText-com.aspose.font.Font-java.lang.String-double-com.aspose.font.RenderingUtils.LineSpacingType-int-int-}
```
public static InputStream drawText(Font font, String text, double fontSize, RenderingUtils.LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth)
```


BitMap'te metin renderleme.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| font | [Font](../../com.aspose.font/font) | Yazı tipi. |
| text | java.lang.String | Metin. |
| fontSize | double | Yazı tipi boyutu. |
| lineSpacingType | [LineSpacingType](../../com.aspose.font/linespacingtype) | Satır aralığı türü. Piksel sayısı veya yazı tipi yüksekliğinin yüzdesi. |
| lineSpacingValue | int | Satır aralığının değeri. |
| maxWidth | int | Ortaya çıkan görüntü için piksel cinsinden maksimum genişlik. |

**Returns:**
java.io.InputStream - Metin içeren PNG görüntüsü, bayt akışı olarak.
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

