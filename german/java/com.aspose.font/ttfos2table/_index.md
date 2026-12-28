---
title: "TtfOs2Table"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt die OS/2-Tabelle der TTF-Schriftdatei dar."
type: docs
weight: 115
url: /de/java/com.aspose.font/ttfos2table/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfOs2Table extends TtfTableBase
```

Stellt die "OS/2"-Tabelle der TTF-Schriftdatei dar.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAchVendId()](#getAchVendId--) | Liest AchVendId-Wert. |
| [getClass()](#getClass--) |  |
| [getFSSelection()](#getFSSelection--) | Enthält Informationen über die Art der Schriftmuster. |
| [getFSType()](#getFSType--) | Liest FSType-Wert. |
| [getLicenseFlags()](#getLicenseFlags--) | Liest eingebettete Flags (fsType) in der Objektrepräsentation. |
| [getOffset()](#getOffset--) | Ermittelt den Versatz vom Anfang des sfnt. |
| [getPanose()](#getPanose--) | Diese 10‑Byte‑Reihe von Zahlen wird verwendet, um die visuellen Merkmale einer bestimmten Schriftart zu beschreiben. |
| [getSCapHeight()](#getSCapHeight--) | Liest SCapHeight-Wert. |
| [getSFamilyClass()](#getSFamilyClass--) | Dieser Parameter ist eine Klassifizierung des Schriftfamilien-Designs. |
| [getSTypoAscender()](#getSTypoAscender--) | Liest STypoAscender-Wert. |
| [getSTypoDescender()](#getSTypoDescender--) | Liest STypoDescender-Wert. |
| [getSTypoLineGap()](#getSTypoLineGap--) | Liest STypoLineGap-Wert. |
| [getSXHeight()](#getSXHeight--) | Liest SXHeight-Wert. |
| [getSupportedTableVersions()](#getSupportedTableVersions--) | Liest unterstützte Versionen der OS/2-Tabelle. |
| [getTag()](#getTag--) | Gibt den Tabellentag zurück. |
| [getTtfTables()](#getTtfTables--) | Verweis auf das TTF-Tabellen-Repository. |
| [getULCodePageRange()](#getULCodePageRange--) | Liest ULCodePageRange-Wert. |
| [getULUnicodeRange()](#getULUnicodeRange--) | Liest ULUnicodeRange-Wert. |
| [getUSBreakChar()](#getUSBreakChar--) | Liest USBreakChar-Wert. |
| [getUSDefaultChar()](#getUSDefaultChar--) | Liest USDefaultChar-Wert. |
| [getUSFirstCharIndex()](#getUSFirstCharIndex--) | Liest den USFirstCharIndex-Wert. |
| [getUSLastCharIndex()](#getUSLastCharIndex--) | Liest den USLastCharIndex-Wert. |
| [getUSLowerOpticalPointSize()](#getUSLowerOpticalPointSize--) | Liest den USLowerOpticalPointSize-Wert. |
| [getUSMaxContext()](#getUSMaxContext--) | Liest den USMaxContext-Wert. |
| [getUSUpperOpticalPointSize()](#getUSUpperOpticalPointSize--) | Liest den USUpperOpticalPointSize-Wert. |
| [getUSWeightClass()](#getUSWeightClass--) | Gibt das visuelle Gewicht (Grad der Schwärzung oder Dicke der Striche) der Zeichen in der Font an. |
| [getUSWidthClass()](#getUSWidthClass--) | Gibt eine relative Änderung des normalen Seitenverhältnisses (Breite‑zu‑Höhe‑Verhältnis) an, wie sie von einem Font-Designer für die Glyphen in einer Font festgelegt wurde. |
| [getUSWinAscent()](#getUSWinAscent--) | Liest den USWinAscent-Wert. |
| [getUSWinDescent()](#getUSWinDescent--) | Liest den USWinDescent-Wert. |
| [getVersion()](#getVersion--) | Liest den Version-Wert. |
| [getXAvgCharWidth()](#getXAvgCharWidth--) | Liest den Parameter Average Character Width. |
| [getYStrikeoutPosition()](#getYStrikeoutPosition--) | Liest den YStrikeoutPosition-Wert. |
| [getYStrikeoutSize()](#getYStrikeoutSize--) | Liest den YStrikeoutSize-Wert. |
| [getYSubscriptXOffset()](#getYSubscriptXOffset--) | Liest den YSubscriptXOffset-Wert. |
| [getYSubscriptXSize()](#getYSubscriptXSize--) | Liest den YSubscriptXSize-Wert. |
| [getYSubscriptYOffset()](#getYSubscriptYOffset--) | Liest den YSubscriptYOffset-Wert. |
| [getYSubscriptYSize()](#getYSubscriptYSize--) | Liest den YSubscriptYSize-Wert. |
| [getYSuperscriptXOffset()](#getYSuperscriptXOffset--) | Liest den YSuperscriptXOffset-Wert. |
| [getYSuperscriptXSize()](#getYSuperscriptXSize--) | Liest den YSuperscriptXSize-Wert. |
| [getYSuperscriptYOffset()](#getYSuperscriptYOffset--) | Liest den YSuperscriptYOffset-Wert. |
| [getYSuperscriptYSize()](#getYSuperscriptYSize--) | Liest den YSuperscriptYSize-Wert. |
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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAchVendId() {#getAchVendId--}
```
public byte[] getAchVendId()
```


Liest AchVendId-Wert.

**Returns:**
byte[] - AchVendId-Wert.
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


Enthält Informationen über die Art der Schriftmuster.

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
int - Die Information.
### getFSType() {#getFSType--}
```
public int getFSType()
```


Liest FSType-Wert.

--------------------

Gibt die Lizenzrechte für das Einbetten von Schriftarten für die Font an.

**Returns:**
int - FSType-Wert.
### getLicenseFlags() {#getLicenseFlags--}
```
public LicenseFlags getLicenseFlags()
```


Liest eingebettete Flags (fsType) in der Objektrepräsentation.

**Returns:**
[LicenseFlags](../../com.aspose.font/licenseflags) - Embedded flags.
### getOffset() {#getOffset--}
```
public long getOffset()
```


Ermittelt den Versatz vom Anfang des sfnt.

**Returns:**
long - Versatz vom Anfang des sfnt.
### getPanose() {#getPanose--}
```
public byte[] getPanose()
```


Diese 10‑Byte‑Reihe von Zahlen wird verwendet, um die visuellen Merkmale einer bestimmten Schriftart zu beschreiben. Diese Merkmale werden anschließend genutzt, um die Schrift mit anderen Schriftarten ähnlichen Aussehens, aber unterschiedlicher Namen, zu verknüpfen.

**Returns:**
byte[] - Die visuellen Merkmale einer bestimmten Schriftart.
### getSCapHeight() {#getSCapHeight--}
```
public short getSCapHeight()
```


Liest SCapHeight-Wert.

**Returns:**
short - SCapHeight‑Wert.
### getSFamilyClass() {#getSFamilyClass--}
```
public short getSFamilyClass()
```


Dieser Parameter ist eine Klassifizierung des Schriftfamilien‑Designs. Die Schriftklasse und Schriftunterklasse sind von IBM registrierte Werte, die jeder Schriftfamilie zugewiesen werden. Dieser Parameter ist dafür vorgesehen, bei Nichtverfügbarkeit der angeforderten Schrift eine alternative Schrift auszuwählen.

**Returns:**
short - Klassifizierung des Schriftfamilien‑Designs.
### getSTypoAscender() {#getSTypoAscender--}
```
public short getSTypoAscender()
```


Liest STypoAscender-Wert.

**Returns:**
short - STypoAscender‑Wert.
### getSTypoDescender() {#getSTypoDescender--}
```
public short getSTypoDescender()
```


Liest STypoDescender-Wert.

**Returns:**
short - STypoDescender‑Wert.
### getSTypoLineGap() {#getSTypoLineGap--}
```
public short getSTypoLineGap()
```


Liest STypoLineGap-Wert.

**Returns:**
short - STypoLineGap‑Wert.
### getSXHeight() {#getSXHeight--}
```
public short getSXHeight()
```


Liest SXHeight-Wert.

**Returns:**
short - SXHeight‑Wert.
### getSupportedTableVersions() {#getSupportedTableVersions--}
```
public int[] getSupportedTableVersions()
```


Liest unterstützte Versionen der OS/2-Tabelle.

**Returns:**
int[] - Unterstützte Versionen der OS/2‑Tabelle.
### getTag() {#getTag--}
```
public static String getTag()
```


Gibt den Tabellentag zurück.

**Returns:**
java.lang.String - Tabellentag.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


Verweis auf das TTF-Tabellen-Repository.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### getULCodePageRange() {#getULCodePageRange--}
```
public long[] getULCodePageRange()
```


Liest ULCodePageRange-Wert.

**Returns:**
long[] - ULCodePageRange‑Wert.
### getULUnicodeRange() {#getULUnicodeRange--}
```
public long[] getULUnicodeRange()
```


Liest ULUnicodeRange-Wert.

**Returns:**
long[] - ULUnicodeRange‑Wert.
### getUSBreakChar() {#getUSBreakChar--}
```
public int getUSBreakChar()
```


Liest USBreakChar-Wert.

**Returns:**
int - USBreakChar‑Wert.
### getUSDefaultChar() {#getUSDefaultChar--}
```
public int getUSDefaultChar()
```


Liest USDefaultChar-Wert.

**Returns:**
int - USDefaultChar‑Wert.
### getUSFirstCharIndex() {#getUSFirstCharIndex--}
```
public int getUSFirstCharIndex()
```


Liest den USFirstCharIndex-Wert.

**Returns:**
int - USFirstCharIndex‑Wert.
### getUSLastCharIndex() {#getUSLastCharIndex--}
```
public int getUSLastCharIndex()
```


Liest den USLastCharIndex-Wert.

**Returns:**
int - USLastCharIndex‑Wert.
### getUSLowerOpticalPointSize() {#getUSLowerOpticalPointSize--}
```
public int getUSLowerOpticalPointSize()
```


Liest den USLowerOpticalPointSize-Wert.

**Returns:**
int - Der USLowerOpticalPointSize‑Wert.
### getUSMaxContext() {#getUSMaxContext--}
```
public int getUSMaxContext()
```


Liest den USMaxContext-Wert.

**Returns:**
int - UsMaxContext‑Wert.
### getUSUpperOpticalPointSize() {#getUSUpperOpticalPointSize--}
```
public int getUSUpperOpticalPointSize()
```


Liest den USUpperOpticalPointSize-Wert.

**Returns:**
int - Der USUpperOpticalPointSize‑Wert.
### getUSWeightClass() {#getUSWeightClass--}
```
public int getUSWeightClass()
```


Gibt das visuelle Gewicht (Grad der Schwärzung oder Dicke der Striche) der Zeichen in der Font an.

**Returns:**
int - Das visuelle Gewicht (Grad der Schwärze oder Strichstärke) der Zeichen in der Schrift.
### getUSWidthClass() {#getUSWidthClass--}
```
public int getUSWidthClass()
```


Gibt eine relative Änderung des normalen Seitenverhältnisses (Breite‑zu‑Höhe‑Verhältnis) an, wie sie von einem Font-Designer für die Glyphen in einer Font festgelegt wurde.

**Returns:**
int - Eine relative Änderung des normalen Seitenverhältnisses (Breite‑zu‑Höhe‑Verhältnis), wie sie von einem Schriftgestalter für die Glyphen einer Schrift festgelegt wurde.
### getUSWinAscent() {#getUSWinAscent--}
```
public int getUSWinAscent()
```


Liest den USWinAscent-Wert.

**Returns:**
int - USWinAscent‑Wert.
### getUSWinDescent() {#getUSWinDescent--}
```
public int getUSWinDescent()
```


Liest den USWinDescent-Wert.

**Returns:**
int - USWinDescent‑Wert.
### getVersion() {#getVersion--}
```
public int getVersion()
```


Liest den Version-Wert.

**Returns:**
int - Versions‑Wert.
### getXAvgCharWidth() {#getXAvgCharWidth--}
```
public short getXAvgCharWidth()
```


Liest den Parameter Average Character Width.

**Returns:**
short - Der Parameter Durchschnittliche Zeichenbreite.
### getYStrikeoutPosition() {#getYStrikeoutPosition--}
```
public short getYStrikeoutPosition()
```


Liest den YStrikeoutPosition-Wert.

**Returns:**
short - YStrikeoutPosition-Wert.
### getYStrikeoutSize() {#getYStrikeoutSize--}
```
public short getYStrikeoutSize()
```


Liest den YStrikeoutSize-Wert.

**Returns:**
short - YStrikeoutSize-Wert.
### getYSubscriptXOffset() {#getYSubscriptXOffset--}
```
public short getYSubscriptXOffset()
```


Liest den YSubscriptXOffset-Wert.

**Returns:**
short - YSubscriptXOffset-Wert.
### getYSubscriptXSize() {#getYSubscriptXSize--}
```
public short getYSubscriptXSize()
```


Liest den YSubscriptXSize-Wert.

**Returns:**
short - YSubscriptXSize-Wert.
### getYSubscriptYOffset() {#getYSubscriptYOffset--}
```
public short getYSubscriptYOffset()
```


Liest den YSubscriptYOffset-Wert.

**Returns:**
short - YSubscriptYOffset-Wert.
### getYSubscriptYSize() {#getYSubscriptYSize--}
```
public short getYSubscriptYSize()
```


Liest den YSubscriptYSize-Wert.

**Returns:**
short - YSubscriptYSize-Wert.
### getYSuperscriptXOffset() {#getYSuperscriptXOffset--}
```
public short getYSuperscriptXOffset()
```


Liest den YSuperscriptXOffset-Wert.

**Returns:**
short - YSuperscriptXOffset-Wert.
### getYSuperscriptXSize() {#getYSuperscriptXSize--}
```
public short getYSuperscriptXSize()
```


Liest den YSuperscriptXSize-Wert.

**Returns:**
short - YSuperscriptXSize-Wert.
### getYSuperscriptYOffset() {#getYSuperscriptYOffset--}
```
public short getYSuperscriptYOffset()
```


Liest den YSuperscriptYOffset-Wert.

**Returns:**
short - YSuperscriptYOffset-Wert.
### getYSuperscriptYSize() {#getYSuperscriptYSize--}
```
public short getYSuperscriptYSize()
```


Liest den YSuperscriptYSize-Wert.

**Returns:**
short - YSuperscriptYSize-Wert.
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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

