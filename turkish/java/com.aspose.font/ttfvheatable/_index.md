---
title: "TtfVheaTable"
second_title: "Aspose.Font Java için API Referansı"
description: "TTF Yazı tipi dosyasının hhea tablosunu temsil eder."
type: docs
weight: 123
url: /tr/java/com.aspose.font/ttfvheatable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfVheaTable extends TtfTableBase
```

TTF Yazı Tipi dosyasının "hhea" tablosunu temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdvanceHeightMax()](#getAdvanceHeightMax--) | AdvanceHeightMax değerini alır. |
| [getAscent()](#getAscent--) | Yükselişi alır. |
| [getCaretOffset()](#getCaretOffset--) | İmleç Ofsetini alır. |
| [getCaretSlopeRise()](#getCaretSlopeRise--) | İmleç Eğim Yükselişini alır. |
| [getCaretSlopeRun()](#getCaretSlopeRun--) | İmleç Eğim Koşusunu alır. |
| [getClass()](#getClass--) |  |
| [getDescent()](#getDescent--) | Alçaklığı alır. |
| [getLineGap()](#getLineGap--) | Satır Boşluğunu alır. |
| [getMetricDataFormat()](#getMetricDataFormat--) | MetricDataFormat'ı alır. |
| [getMinBottomSideBearing()](#getMinBottomSideBearing--) | MinBottomSideBearing'ı alır. |
| [getMinTopSideBearing()](#getMinTopSideBearing--) | MinTopSideBearing'ı alır. |
| [getNumOfLongVerMetrics()](#getNumOfLongVerMetrics--) | MetricDataFormat'ı alır. |
| [getOffset()](#getOffset--) | sfnt'nin başlangıcından ofseti alır. |
| [getTag()](#getTag--) | Tablo etiketini alır. |
| [getTtfTables()](#getTtfTables--) | TTF tablo deposuna referans. |
| [getVersion()](#getVersion--) | Dikey başlık tablosunun sürüm numarasını alır. |
| [getYMaxExtent()](#getYMaxExtent--) | Alır \_yMaxExtent. |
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
### getAdvanceHeightMax() {#getAdvanceHeightMax--}
```
public short getAdvanceHeightMax()
```


AdvanceHeightMax'i alır. Yazı tipinde bulunan FUnits cinsinden maksimum ilerleme yüksekliği ölçümü.

**Returns:**
short - Bu AdvanceHeightMax.
### getAscent() {#getAscent--}
```
public short getAscent()
```


Yükselişi alır. Merkez çizgiden önceki satırın \u2019s \_descent'e kadar FUnits cinsinden mesafe.

**Returns:**
short - Yükseliş.
### getCaretOffset() {#getCaretOffset--}
```
public short getCaretOffset()
```


İmleç Ofsetini alır.

**Returns:**
short - İmleç Ofseti.
### getCaretSlopeRise() {#getCaretSlopeRise--}
```
public short getCaretSlopeRise()
```


İmleç Eğim Yükselişini alır.

**Returns:**
short - İmleç Eğim Yükselişi.
### getCaretSlopeRun() {#getCaretSlopeRun--}
```
public short getCaretSlopeRun()
```


İmleç Eğim Koşusunu alır.

**Returns:**
short - İmleç Eğim Koşusu.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDescent() {#getDescent--}
```
public short getDescent()
```


Alçaklığı alır. Merkez çizgiden sonraki satırın \u2019s \_ascent'e kadar FUnits cinsinden mesafe.

**Returns:**
short - Alçaklık.
### getLineGap() {#getLineGap--}
```
public short getLineGap()
```


Satır Boşluğunu alır. Bu yazı tipi için dikey tipografik boşluk.

**Returns:**
short - Satır Boşluğu.
### getMetricDataFormat() {#getMetricDataFormat--}
```
public short getMetricDataFormat()
```


MetricDataFormat'ı alır.

**Returns:**
short - MetricDataFormat.
### getMinBottomSideBearing() {#getMinBottomSideBearing--}
```
public short getMinBottomSideBearing()
```


MinBottomSideBearing'ı alır. Yazı tipinde bulunan, FUnits cinsinden minimum alt yan boşluk ölçümü.

**Returns:**
short - MinBottomSideBearing.
### getMinTopSideBearing() {#getMinTopSideBearing--}
```
public short getMinTopSideBearing()
```


MinTopSideBearing değerini alır. Yazı tipinde bulunan minimum üst yan taşıma ölçümü, FUnits cinsinden.

**Returns:**
short - MinTopSideBearing.
### getNumOfLongVerMetrics() {#getNumOfLongVerMetrics--}
```
public int getNumOfLongVerMetrics()
```


MetricDataFormat değerini alır. Dikey ölçü tablosundaki ilerleme yüksekliklerinin sayısı.

**Returns:**
int - MetricDataFormat.
### getOffset() {#getOffset--}
```
public long getOffset()
```


sfnt'nin başlangıcından ofseti alır.

**Returns:**
long - sfnt'nin başlangıcından ofset.
### getTag() {#getTag--}
```
public static String getTag()
```


Tablo etiketini alır.

**Returns:**
java.lang.String - etiket.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


TTF tablo deposuna referans.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### getVersion() {#getVersion--}
```
public Version16Dot16 getVersion()
```


Dikey başlık tablosunun sürüm numarasını alır.

**Returns:**
[Version16Dot16](../../com.aspose.font/version16dot16) - The Version number of the vertical header table.
### getYMaxExtent() {#getYMaxExtent--}
```
public short getYMaxExtent()
```


Alır \_yMaxExtent.

**Returns:**
short - \_yMaxExtent.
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

