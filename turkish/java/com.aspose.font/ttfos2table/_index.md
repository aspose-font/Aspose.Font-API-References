---
title: "TtfOs2Table"
second_title: "Aspose.Font Java için API Referansı"
description: "TTF Yazı Tipi dosyasının OS/2 tablosunu temsil eder."
type: docs
weight: 115
url: /tr/java/com.aspose.font/ttfos2table/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfOs2Table extends TtfTableBase
```

TTF Yazı Tipi dosyasının "OS/2" tablosunu temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAchVendId()](#getAchVendId--) | AchVendId değerini alır. |
| [getClass()](#getClass--) |  |
| [getFSSelection()](#getFSSelection--) | Yazı tipi desenlerinin doğasıyla ilgili bilgileri içerir. |
| [getFSType()](#getFSType--) | FSType değerini alır. |
| [getLicenseFlags()](#getLicenseFlags--) | Nesne temsilinde gömülü bayrakları (fsType) alır. |
| [getOffset()](#getOffset--) | sfnt'nin başlangıcından ofseti alır. |
| [getPanose()](#getPanose--) | Bu 10 baytlık sayı serisi, belirli bir yazı tipinin görsel özelliklerini tanımlamak için kullanılır. |
| [getSCapHeight()](#getSCapHeight--) | SCapHeight değerini alır. |
| [getSFamilyClass()](#getSFamilyClass--) | Bu parametre, yazı tipi ailesi tasarımının bir sınıflandırmasıdır. |
| [getSTypoAscender()](#getSTypoAscender--) | STypoAscender değerini alır. |
| [getSTypoDescender()](#getSTypoDescender--) | STypoDescender değerini alır. |
| [getSTypoLineGap()](#getSTypoLineGap--) | STypoLineGap değerini alır. |
| [getSXHeight()](#getSXHeight--) | SXHeight değerini alır. |
| [getSupportedTableVersions()](#getSupportedTableVersions--) | OS/2 tablosunun desteklenen sürümlerini alır. |
| [getTag()](#getTag--) | Tablo etiketini alır. |
| [getTtfTables()](#getTtfTables--) | TTF tablo deposuna referans. |
| [getULCodePageRange()](#getULCodePageRange--) | ULCodePageRange değerini alır. |
| [getULUnicodeRange()](#getULUnicodeRange--) | ULUnicodeRange değerini alır. |
| [getUSBreakChar()](#getUSBreakChar--) | USBreakChar değerini alır. |
| [getUSDefaultChar()](#getUSDefaultChar--) | USDefaultChar değerini alır. |
| [getUSFirstCharIndex()](#getUSFirstCharIndex--) | USFirstCharIndex değerini alır. |
| [getUSLastCharIndex()](#getUSLastCharIndex--) | USLastCharIndex değerini alır. |
| [getUSLowerOpticalPointSize()](#getUSLowerOpticalPointSize--) | USLowerOpticalPointSize değerini alır. |
| [getUSMaxContext()](#getUSMaxContext--) | USMaxContext değerini alır. |
| [getUSUpperOpticalPointSize()](#getUSUpperOpticalPointSize--) | USUpperOpticalPointSize değerini alır. |
| [getUSWeightClass()](#getUSWeightClass--) | Font'taki karakterlerin görsel ağırlığını (siyahlık derecesi veya çizgi kalınlığı) gösterir. |
| [getUSWidthClass()](#getUSWidthClass--) | Font tasarımcısı tarafından bir Font'taki glifler için belirtilen normal en‑boy oranından (genişlik‑yükseklik oranı) göreceli bir değişikliği gösterir. |
| [getUSWinAscent()](#getUSWinAscent--) | USWinAscent değerini alır. |
| [getUSWinDescent()](#getUSWinDescent--) | USWinDescent değerini alır. |
| [getVersion()](#getVersion--) | Version değerini alır. |
| [getXAvgCharWidth()](#getXAvgCharWidth--) | Ortalama Karakter Genişliği parametresini alır. |
| [getYStrikeoutPosition()](#getYStrikeoutPosition--) | YStrikeoutPosition değerini alır. |
| [getYStrikeoutSize()](#getYStrikeoutSize--) | YStrikeoutSize değerini alır. |
| [getYSubscriptXOffset()](#getYSubscriptXOffset--) | YSubscriptXOffset değerini alır. |
| [getYSubscriptXSize()](#getYSubscriptXSize--) | YSubscriptXSize değerini alır. |
| [getYSubscriptYOffset()](#getYSubscriptYOffset--) | YSubscriptYOffset değerini alır. |
| [getYSubscriptYSize()](#getYSubscriptYSize--) | YSubscriptYSize değerini alır. |
| [getYSuperscriptXOffset()](#getYSuperscriptXOffset--) | YSuperscriptXOffset değerini alır. |
| [getYSuperscriptXSize()](#getYSuperscriptXSize--) | YSuperscriptXSize değerini alır. |
| [getYSuperscriptYOffset()](#getYSuperscriptYOffset--) | YSuperscriptYOffset değerini alır. |
| [getYSuperscriptYSize()](#getYSuperscriptYSize--) | YSuperscriptYSize değerini alır. |
| [hashCode()](#hashCode--) |  |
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
### getAchVendId() {#getAchVendId--}
```
public byte[] getAchVendId()
```


AchVendId değerini alır.

**Returns:**
byte[] - AchVendId değeri.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFSSelection() {#getFSSelection--}
```
public int getFSSelection()
```


Yazı tipi desenlerinin doğasıyla ilgili bilgileri içerir.

> ```
> 0	bit 1	ITALIC	Font contains Italic characters, otherwise they are upright.
>  1	 	    UNDERSCORE	Characters are underscored.
>  2	 	    NEGATIVE	Characters have their foreground and background reversed.
>  3	 	    OUTLINED	Outline (hollow) characters, otherwise they are solid.
>  4	 	    STRIKEOUT	Characters are overstruck.
>  5	bit 0	BOLD	Characters are emboldened.
>  6	 	    REGULAR	Characters are in the standard weight/style for the font.
> ```

**Returns:**
int - Bilgi.
### getFSType() {#getFSType--}
```
public int getFSType()
```


FSType değerini alır.

--------------------

Font için gömme lisans haklarını gösterir.

**Returns:**
int - FSType değeri.
### getLicenseFlags() {#getLicenseFlags--}
```
public LicenseFlags getLicenseFlags()
```


Nesne temsilinde gömülü bayrakları (fsType) alır.

**Returns:**
[LicenseFlags](../../com.aspose.font/licenseflags) - Embedded flags.
### getOffset() {#getOffset--}
```
public long getOffset()
```


sfnt'nin başlangıcından ofseti alır.

**Returns:**
long - sfnt'nin başlangıcından ofset.
### getPanose() {#getPanose--}
```
public byte[] getPanose()
```


Bu 10 baytlık sayı serisi, belirli bir yazı tipinin görsel özelliklerini tanımlamak için kullanılır. Bu özellikler daha sonra, farklı adlara sahip benzer görünümlü yazı tipleriyle fontu ilişkilendirmek için kullanılır.

**Returns:**
byte[] - Belirli bir yazı tipinin görsel özellikleri.
### getSCapHeight() {#getSCapHeight--}
```
public short getSCapHeight()
```


SCapHeight değerini alır.

**Returns:**
short - SCapHeight değeri.
### getSFamilyClass() {#getSFamilyClass--}
```
public short getSFamilyClass()
```


Bu parametre, yazı tipi ailesi tasarımının bir sınıflandırmasıdır. Yazı tipi sınıfı ve alt sınıfı, IBM tarafından her yazı tipi ailesine atanan kayıtlı değerlerdir. Bu parametre, istenen yazı tipi mevcut olmadığında alternatif bir yazı tipi seçmek için kullanılmak üzere tasarlanmıştır.

**Returns:**
short - Yazı tipi ailesi tasarımının sınıflandırması.
### getSTypoAscender() {#getSTypoAscender--}
```
public short getSTypoAscender()
```


STypoAscender değerini alır.

**Returns:**
short - STypoAscender değeri.
### getSTypoDescender() {#getSTypoDescender--}
```
public short getSTypoDescender()
```


STypoDescender değerini alır.

**Returns:**
short - STypoDescender değeri.
### getSTypoLineGap() {#getSTypoLineGap--}
```
public short getSTypoLineGap()
```


STypoLineGap değerini alır.

**Returns:**
short - STypoLineGap değeri.
### getSXHeight() {#getSXHeight--}
```
public short getSXHeight()
```


SXHeight değerini alır.

**Returns:**
short - SXHeight değeri.
### getSupportedTableVersions() {#getSupportedTableVersions--}
```
public int[] getSupportedTableVersions()
```


OS/2 tablosunun desteklenen sürümlerini alır.

**Returns:**
int[] - OS/2 tablosunun desteklenen sürümleri.
### getTag() {#getTag--}
```
public static String getTag()
```


Tablo etiketini alır.

**Returns:**
java.lang.String - Tablo etiketi.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


TTF tablo deposuna referans.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### getULCodePageRange() {#getULCodePageRange--}
```
public long[] getULCodePageRange()
```


ULCodePageRange değerini alır.

**Returns:**
long[] - ULCodePageRange değeri.
### getULUnicodeRange() {#getULUnicodeRange--}
```
public long[] getULUnicodeRange()
```


ULUnicodeRange değerini alır.

**Returns:**
long[] - ULUnicodeRange değeri.
### getUSBreakChar() {#getUSBreakChar--}
```
public int getUSBreakChar()
```


USBreakChar değerini alır.

**Returns:**
int - USBreakChar değeri.
### getUSDefaultChar() {#getUSDefaultChar--}
```
public int getUSDefaultChar()
```


USDefaultChar değerini alır.

**Returns:**
int - USDefaultChar değeri.
### getUSFirstCharIndex() {#getUSFirstCharIndex--}
```
public int getUSFirstCharIndex()
```


USFirstCharIndex değerini alır.

**Returns:**
int - USFirstCharIndex değeri.
### getUSLastCharIndex() {#getUSLastCharIndex--}
```
public int getUSLastCharIndex()
```


USLastCharIndex değerini alır.

**Returns:**
int - USLastCharIndex değeri.
### getUSLowerOpticalPointSize() {#getUSLowerOpticalPointSize--}
```
public int getUSLowerOpticalPointSize()
```


USLowerOpticalPointSize değerini alır.

**Returns:**
int - USLowerOpticalPointSize değeri.
### getUSMaxContext() {#getUSMaxContext--}
```
public int getUSMaxContext()
```


USMaxContext değerini alır.

**Returns:**
int - UsMaxContext değeri.
### getUSUpperOpticalPointSize() {#getUSUpperOpticalPointSize--}
```
public int getUSUpperOpticalPointSize()
```


USUpperOpticalPointSize değerini alır.

**Returns:**
int - USUpperOpticalPointSize değeri.
### getUSWeightClass() {#getUSWeightClass--}
```
public int getUSWeightClass()
```


Font'taki karakterlerin görsel ağırlığını (siyahlık derecesi veya çizgi kalınlığı) gösterir.

**Returns:**
int - Fonttaki karakterlerin görsel ağırlığı (karalığın derecesi veya çizgi kalınlığı).
### getUSWidthClass() {#getUSWidthClass--}
```
public int getUSWidthClass()
```


Font tasarımcısı tarafından bir Font'taki glifler için belirtilen normal en‑boy oranından (genişlik‑yükseklik oranı) göreceli bir değişikliği gösterir.

**Returns:**
int - Font tasarımcısı tarafından glyph'ler için belirtilen normal en‑boy oranından (genişlik / yükseklik oranı) göreceli bir değişim.
### getUSWinAscent() {#getUSWinAscent--}
```
public int getUSWinAscent()
```


USWinAscent değerini alır.

**Returns:**
int - USWinAscent değeri.
### getUSWinDescent() {#getUSWinDescent--}
```
public int getUSWinDescent()
```


USWinDescent değerini alır.

**Returns:**
int - USWinDescent değeri.
### getVersion() {#getVersion--}
```
public int getVersion()
```


Version değerini alır.

**Returns:**
int - Versiyon değeri.
### getXAvgCharWidth() {#getXAvgCharWidth--}
```
public short getXAvgCharWidth()
```


Ortalama Karakter Genişliği parametresini alır.

**Returns:**
short - Ortalama Karakter Genişliği parametresi.
### getYStrikeoutPosition() {#getYStrikeoutPosition--}
```
public short getYStrikeoutPosition()
```


YStrikeoutPosition değerini alır.

**Returns:**
kısa - YStrikeoutPosition değeri.
### getYStrikeoutSize() {#getYStrikeoutSize--}
```
public short getYStrikeoutSize()
```


YStrikeoutSize değerini alır.

**Returns:**
kısa - YStrikeoutSize değeri.
### getYSubscriptXOffset() {#getYSubscriptXOffset--}
```
public short getYSubscriptXOffset()
```


YSubscriptXOffset değerini alır.

**Returns:**
kısa - YSubscriptXOffset değeri.
### getYSubscriptXSize() {#getYSubscriptXSize--}
```
public short getYSubscriptXSize()
```


YSubscriptXSize değerini alır.

**Returns:**
kısa - YSubscriptXSize değeri.
### getYSubscriptYOffset() {#getYSubscriptYOffset--}
```
public short getYSubscriptYOffset()
```


YSubscriptYOffset değerini alır.

**Returns:**
kısa - YSubscriptYOffset değeri.
### getYSubscriptYSize() {#getYSubscriptYSize--}
```
public short getYSubscriptYSize()
```


YSubscriptYSize değerini alır.

**Returns:**
kısa - YSubscriptYSize değeri.
### getYSuperscriptXOffset() {#getYSuperscriptXOffset--}
```
public short getYSuperscriptXOffset()
```


YSuperscriptXOffset değerini alır.

**Returns:**
kısa - YSuperscriptXOffset değeri.
### getYSuperscriptXSize() {#getYSuperscriptXSize--}
```
public short getYSuperscriptXSize()
```


YSuperscriptXSize değerini alır.

**Returns:**
kısa - YSuperscriptXSize değeri.
### getYSuperscriptYOffset() {#getYSuperscriptYOffset--}
```
public short getYSuperscriptYOffset()
```


YSuperscriptYOffset değerini alır.

**Returns:**
kısa - YSuperscriptYOffset değeri.
### getYSuperscriptYSize() {#getYSuperscriptYSize--}
```
public short getYSuperscriptYSize()
```


YSuperscriptYSize değerini alır.

**Returns:**
kısa - YSuperscriptYSize değeri.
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

