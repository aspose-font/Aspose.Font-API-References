---
title: "FontEnvironment"
second_title: "Aspose.Font Java için API Referansı"
description: "Mevcut ortam ve platform hakkında bilgi sağlar."
type: docs
weight: 41
url: /tr/java/com.aspose.font/fontenvironment/
---
**Inheritance:**
java.lang.Object
```
public class FontEnvironment
```

Mevcut ortam ve platform hakkında bilgi sağlar.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCffCommonFontsSettings()](#getCffCommonFontsSettings--) | CFF yazı tipleri için ortak ayarlar. |
| [getClass()](#getClass--) |  |
| [getCurrent()](#getCurrent--) | Mevcut ortamı alır. |
| [getCurrentPlatformId()](#getCurrentPlatformId--) | Mevcut platform kimliğini alır. |
| [getFontSpecificEncodings()](#getFontSpecificEncodings--) | Kullanıcı‑bilinçli Yazı tipleri için belirli kodlamaları depolar. |
| [getStrictness()](#getStrictness--) | Bazı Yazı tipleri beklenmeyen veri, belirtilmemiş özellikler içerebilir veya kaba bir şekilde kırpılmış olabilir. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setStrictness(FontEnvironment.ParsingStrictness value)](#setStrictness-com.aspose.font.FontEnvironment.ParsingStrictness-) | Bazı Yazı tipleri beklenmeyen veri, belirtilmemiş özellikler içerebilir veya kaba bir şekilde kırpılmış olabilir. |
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
### getCffCommonFontsSettings() {#getCffCommonFontsSettings--}
```
public static CffFontsSettings getCffCommonFontsSettings()
```


CFF yazı tipleri için ortak ayarlar.

**Returns:**
[CffFontsSettings](../../com.aspose.font/cfffontssettings)
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCurrent() {#getCurrent--}
```
public static FontEnvironment getCurrent()
```


Mevcut ortamı alır.

**Returns:**
[FontEnvironment](../../com.aspose.font/fontenvironment) - Current environment.
### getCurrentPlatformId() {#getCurrentPlatformId--}
```
public int getCurrentPlatformId()
```


Mevcut platform kimliğini alır.

**Returns:**
int - Mevcut platform kimliği.
### getFontSpecificEncodings() {#getFontSpecificEncodings--}
```
public FontSpecificEncodings getFontSpecificEncodings()
```


Kullanıcı‑bilinçli Yazı tipleri için belirli kodlamaları depolar. Örneğin, PDF Adobe Symbol ve ZapfDingbats özel kodlamalarını kullanır.

**Returns:**
[FontSpecificEncodings](../../com.aspose.font/fontspecificencodings) - Specific encodings for consumer-aware Fonts.
### getStrictness() {#getStrictness--}
```
public FontEnvironment.ParsingStrictness getStrictness()
```


Bazı Yazı tipleri beklenmeyen veri, belirtilmemiş özellikler içerebilir veya kaba bir şekilde kırpılmış olabilir. Olası Yazı tipi yetersizliklerine bakılmaksızın herhangi bir yazı tipini açmak isteyen kullanıcılar için toleranslı ayar önerilir. Yazı tipi iç yapıları tutarlı olması garanti edilmez. Çoğunlukla geçerli ve sağlam Yazı tiplerini açmak isteyen kullanıcılar için katı ayar önerilir.

**Returns:**
[ParsingStrictness](../../com.aspose.font/parsingstrictness) - Strictness.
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




### setStrictness(FontEnvironment.ParsingStrictness value) {#setStrictness-com.aspose.font.FontEnvironment.ParsingStrictness-}
```
public void setStrictness(FontEnvironment.ParsingStrictness value)
```


Bazı Yazı tipleri beklenmeyen veri, belirtilmemiş özellikler içerebilir veya kaba bir şekilde kırpılmış olabilir. Olası Yazı tipi yetersizliklerine bakılmaksızın herhangi bir yazı tipini açmak isteyen kullanıcılar için toleranslı ayar önerilir. Yazı tipi iç yapıları tutarlı olması garanti edilmez. Çoğunlukla geçerli ve sağlam Yazı tiplerini açmak isteyen kullanıcılar için katı ayar önerilir.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| value | [ParsingStrictness](../../com.aspose.font/parsingstrictness) | Katılık. |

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

