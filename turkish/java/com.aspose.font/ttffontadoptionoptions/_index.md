---
title: "TtfFontAdoptionOptions"
second_title: "Aspose.Font Java için API Referansı"
description: "Yazı tipleri oluşturmanın bir yolunu tanımlar"
type: docs
weight: 103
url: /tr/java/com.aspose.font/ttffontadoptionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontAdoptionOptions](../../com.aspose.font/fontadoptionoptions)
```
public class TtfFontAdoptionOptions extends FontAdoptionOptions
```

Yazı tipleri oluşturmanın bir yolunu tanımlar
## Yapıcılar

| Yapıcı | Açıklama |
| --- | --- |
| [TtfFontAdoptionOptions()](#TtfFontAdoptionOptions--) | Yeni bir font benimseme nesnesi oluşturur |
| [TtfFontAdoptionOptions(boolean adoptHinting)](#TtfFontAdoptionOptions-boolean-) | Yeni bir font benimseme nesnesi oluşturur |
| [TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)](#TtfFontAdoptionOptions-boolean-boolean-) | Yeni bir font benimseme nesnesi oluşturur |
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdoptHinting()](#getAdoptHinting--) | Yeni font oluşturulurken ortak ipucu yapılarını benimsemek için bir seçenek ayarlar |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [isCopyFontDefinition()](#isCopyFontDefinition--) | Etkinleştirildiğinde, FontDefinition nesnesinin kaynak fonttan kopyalanması gerektiğini belirtir. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAdoptHinting(boolean value)](#setAdoptHinting-boolean-) |  |
| [setCopyFontDefinition(boolean copyFontDefinition)](#setCopyFontDefinition-boolean-) | Etkinleştirildiğinde, FontDefinition nesnesinin kaynak fonttan kopyalanması gerektiğini belirtir. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfFontAdoptionOptions() {#TtfFontAdoptionOptions--}
```
public TtfFontAdoptionOptions()
```


Yeni bir font benimseme nesnesi oluşturur

### TtfFontAdoptionOptions(boolean adoptHinting) {#TtfFontAdoptionOptions-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting)
```


Yeni bir font benimseme nesnesi oluşturur

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| adoptHinting | boolean | yeni yazı tipi oluşturulurken ortak ipucu yapıların benimsenebileceği durum için davranışı bildirir, doğru ise - ortak ipucu yapılar benimsenmelidir |

### TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition) {#TtfFontAdoptionOptions-boolean-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)
```


Yeni bir font benimseme nesnesi oluşturur

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| adoptHinting | boolean | yeni yazı tipi oluşturulurken ortak ipucu yapıların benimsenebileceği durum için davranışı bildirir, doğru ise - ortak ipucu yapılar benimsenmelidir. |
| copyFontDefinition | boolean | Orijinal yazı tipinden FontDefinition nesnesinin kopyalanmasını belirtir. |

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
### getAdoptHinting() {#getAdoptHinting--}
```
public boolean getAdoptHinting()
```


Yeni font oluşturulurken ortak ipucu yapılarını benimsemek için bir seçenek ayarlar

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
### isCopyFontDefinition() {#isCopyFontDefinition--}
```
public boolean isCopyFontDefinition()
```


Etkinleştirildiğinde, FontDefinition nesnesinin kaynak yazı tipinden kopyalanması gerektiğini belirtir. Varsayılan olarak, FontDefinition nesnesi orijinalden yeni bir TrueType yazı tipi oluşturulurken kopyalanmaz, çünkü yeni oluşturulan yazı tipi orijinalin %100 kopyası değildir, bu da yazı tipleri aynı olmasa da FontDefinition nesneleri aynı olduğunda mantıksal bir tutarsızlığa yol açabilir. Ancak birçok yazı tipi oluşturma senaryosunda kaynak yazı tipinden FontDefinition bilgilerini depolamak gerekir ve bu bayrak bu yeteneği sağlar. Bunu ayarlayarak, yukarıda açıklanan olası mantıksal tutarsızlık riskini kabul etmiş olursunuz. Varsayılan olarak false.

**Returns:**
boolean - font tanımı kopyalama etkinse true
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAdoptHinting(boolean value) {#setAdoptHinting-boolean-}
```
public void setAdoptHinting(boolean value)
```




**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| değer | boolean |  |

### setCopyFontDefinition(boolean copyFontDefinition) {#setCopyFontDefinition-boolean-}
```
public void setCopyFontDefinition(boolean copyFontDefinition)
```


Etkinleştirildiğinde, FontDefinition nesnesinin kaynak yazı tipinden kopyalanması gerektiğini belirtir. Varsayılan olarak, FontDefinition nesnesi orijinalden yeni bir TrueType yazı tipi oluşturulurken kopyalanmaz, çünkü yeni oluşturulan yazı tipi orijinalin %100 kopyası değildir, bu da yazı tipleri aynı olmasa da FontDefinition nesneleri aynı olduğunda mantıksal bir tutarsızlığa yol açabilir. Ancak birçok yazı tipi oluşturma senaryosunda kaynak yazı tipinden FontDefinition bilgilerini depolamak gerekir ve bu bayrak bu yeteneği sağlar. Bunu ayarlayarak, yukarıda açıklanan olası mantıksal tutarsızlık riskini kabul etmiş olursunuz. Varsayılan olarak false.

**Parameters:**
| Parametre | Tür | Açıklama |
| --- | --- | --- |
| copyFontDefinition | boolean | ayarlanacak değer |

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

