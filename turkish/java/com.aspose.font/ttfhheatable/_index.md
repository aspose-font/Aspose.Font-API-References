---
title: "TtfHheaTable"
second_title: "Aspose.Font Java için API Referansı"
description: "TTF Yazı tipi dosyasının hhea tablosunu temsil eder."
type: docs
weight: 109
url: /tr/java/com.aspose.font/ttfhheatable/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfHheaTable extends TtfTableBase
```

TTF Yazı Tipi dosyasının "hhea" tablosunu temsil eder.
## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdvanceWidthMax()](#getAdvanceWidthMax--) | uFWord advanceWidthMax değerini alır; yatay ölçülerle tutarlı olmalıdır. |
| [getAscent()](#getAscent--) | Yükselişi alır. |
| [getCaretOffset()](#getCaretOffset--) | İmleç ofsetini alır. |
| [getCaretSlopeRise()](#getCaretSlopeRise--) | İmleç eğim yükselişini alır. |
| [getCaretSlopeRun()](#getCaretSlopeRun--) | İmleç eğim koşusunu alır. |
| [getClass()](#getClass--) |  |
| [getDescent()](#getDescent--) | Alçaklığı alır. |
| [getLineGap()](#getLineGap--) | Satır boşluğunu alır. |
| [getMetricDataFormat()](#getMetricDataFormat--) | Ölçüm verilerinin formatını alır. |
| [getMinLeftSideBearing()](#getMinLeftSideBearing--) | MinLeftSideBearing değerini alır. |
| [getMinRightSideBearing()](#getMinRightSideBearing--) | MinRightSideBearing değerini alır. |
| [getNumOfLongHorMetrics()](#getNumOfLongHorMetrics--) | uint16 numOfLongHorMetrics değerini alır; ölçüm tablosundaki ilerleme genişliklerinin sayısı. |
| [getOffset()](#getOffset--) | sfnt'nin başlangıcından ofseti alır. |
| [getTag()](#getTag--) | Tablo etiketini alır. |
| [getTtfTables()](#getTtfTables--) | TTF tablo deposuna referans. |
| [getVersion()](#getVersion--) | \_version değerini alır. |
| [getXMaxExtent()](#getXMaxExtent--) | XMaxExtent değerini alır. |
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
### getAdvanceWidthMax() {#getAdvanceWidthMax--}
```
public int getAdvanceWidthMax()
```


uFWord advanceWidthMax değerini alır; yatay ölçülerle tutarlı olmalıdır.

**Returns:**
int - uFWord advanceWidthMax yatay ölçülerle tutarlı olmalıdır.
### getAscent() {#getAscent--}
```
public short getAscent()
```


Yükselişi alır.

**Returns:**
short - yükseliş.
### getCaretOffset() {#getCaretOffset--}
```
public short getCaretOffset()
```


İmleç ofsetini alır.

**Returns:**
short - imleç ofseti.
### getCaretSlopeRise() {#getCaretSlopeRise--}
```
public short getCaretSlopeRise()
```


İmleç eğim yükselişini alır.

**Returns:**
short - imleç eğim yükselişi.
### getCaretSlopeRun() {#getCaretSlopeRun--}
```
public short getCaretSlopeRun()
```


İmleç eğim koşusunu alır.

**Returns:**
short - imleç eğim koşusu.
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


Alçaklığı alır.

**Returns:**
short - Alçaklık.
### getLineGap() {#getLineGap--}
```
public short getLineGap()
```


Satır boşluğunu alır.

**Returns:**
short - SatırAralığı.
### getMetricDataFormat() {#getMetricDataFormat--}
```
public short getMetricDataFormat()
```


Ölçüm verilerinin formatını alır.

**Returns:**
short - Ölçüm verilerinin formatı.
### getMinLeftSideBearing() {#getMinLeftSideBearing--}
```
public short getMinLeftSideBearing()
```


MinLeftSideBearing değerini alır.

**Returns:**
short - MinLeftSideBearing değeri.
### getMinRightSideBearing() {#getMinRightSideBearing--}
```
public short getMinRightSideBearing()
```


MinRightSideBearing değerini alır.

**Returns:**
short - MinRightSideBearing değeri.
### getNumOfLongHorMetrics() {#getNumOfLongHorMetrics--}
```
public int getNumOfLongHorMetrics()
```


uint16 numOfLongHorMetrics değerini alır; ölçüm tablosundaki ilerleme genişliklerinin sayısı.

**Returns:**
int - UInt16 numOfLongHorMetrics ölçüm tablosundaki ilerleme genişliklerinin sayısı.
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
java.lang.String - Tablo etiketi.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


TTF tablo deposuna referans.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### getVersion() {#getVersion--}
```
public float getVersion()
```


\_version değerini alır.

**Returns:**
float - Tablo formatı \_version.
### getXMaxExtent() {#getXMaxExtent--}
```
public short getXMaxExtent()
```


XMaxExtent değerini alır.

**Returns:**
short - XMaxExtent değeri.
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

