---
title: "TtfOs2Table"
second_title: "Aspose.Font för Java API-referens"
description: "Representerar OS/2‑tabellen i TTF‑teckensnittsfilen."
type: docs
weight: 115
url: /sv/java/com.aspose.font/ttfos2table/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfOs2Table extends TtfTableBase
```

Representerar "OS/2"-tabellen i TTF-typsnittsfilen
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAchVendId()](#getAchVendId--) | Hämtar AchVendId‑värdet. |
| [getClass()](#getClass--) |  |
| [getFSSelection()](#getFSSelection--) | Innehåller information om naturen av teckensnittsmönstren. |
| [getFSType()](#getFSType--) | Hämtar FSType‑värdet. |
| [getLicenseFlags()](#getLicenseFlags--) | Hämtar inbäddade flaggor (fsType) i objektrepresentationen. |
| [getOffset()](#getOffset--) | Hämtar förskjutning från början av sfnt. |
| [getPanose()](#getPanose--) | Denna serie av 10 byte med siffror används för att beskriva de visuella egenskaperna hos ett givet typsnitt. |
| [getSCapHeight()](#getSCapHeight--) | Hämtar SCapHeight‑värdet. |
| [getSFamilyClass()](#getSFamilyClass--) | Denna parameter är en klassificering av teckensnittsfamiljens design. |
| [getSTypoAscender()](#getSTypoAscender--) | Hämtar STypoAscender‑värdet. |
| [getSTypoDescender()](#getSTypoDescender--) | Hämtar STypoDescender‑värdet. |
| [getSTypoLineGap()](#getSTypoLineGap--) | Hämtar STypoLineGap‑värdet. |
| [getSXHeight()](#getSXHeight--) | Hämtar SXHeight‑värdet. |
| [getSupportedTableVersions()](#getSupportedTableVersions--) | Hämtar stödjade versioner av OS/2‑tabellen. |
| [getTag()](#getTag--) | Hämtar tabelltagg. |
| [getTtfTables()](#getTtfTables--) | Referens till TTF-tabellens lagringsplats. |
| [getULCodePageRange()](#getULCodePageRange--) | Hämtar ULCodePageRange‑värdet. |
| [getULUnicodeRange()](#getULUnicodeRange--) | Hämtar ULUnicodeRange‑värdet. |
| [getUSBreakChar()](#getUSBreakChar--) | Hämtar USBreakChar‑värdet. |
| [getUSDefaultChar()](#getUSDefaultChar--) | Hämtar USDefaultChar‑värdet. |
| [getUSFirstCharIndex()](#getUSFirstCharIndex--) | Hämtar USFirstCharIndex‑värdet. |
| [getUSLastCharIndex()](#getUSLastCharIndex--) | Hämtar USLastCharIndex‑värdet. |
| [getUSLowerOpticalPointSize()](#getUSLowerOpticalPointSize--) | Hämtar USLowerOpticalPointSize‑värdet. |
| [getUSMaxContext()](#getUSMaxContext--) | Hämtar USMaxContext‑värdet. |
| [getUSUpperOpticalPointSize()](#getUSUpperOpticalPointSize--) | Hämtar USUpperOpticalPointSize‑värdet. |
| [getUSWeightClass()](#getUSWeightClass--) | Indikerar den visuella vikten (grad av svarthet eller tjocklek på strecken) för tecknen i teckensnittet. |
| [getUSWidthClass()](#getUSWidthClass--) | Indikerar en relativ förändring från det normala bildförhållandet (bredd‑till‑höjd‑förhållande) enligt vad en teckensnittdesigner specificerat för glyferna i ett teckensnitt. |
| [getUSWinAscent()](#getUSWinAscent--) | Hämtar USWinAscent‑värdet. |
| [getUSWinDescent()](#getUSWinDescent--) | Hämtar USWinDescent‑värdet. |
| [getVersion()](#getVersion--) | Hämtar Version‑värdet. |
| [getXAvgCharWidth()](#getXAvgCharWidth--) | Hämtar parametern för genomsnittlig teckenbredd. |
| [getYStrikeoutPosition()](#getYStrikeoutPosition--) | Hämtar YStrikeoutPosition‑värdet. |
| [getYStrikeoutSize()](#getYStrikeoutSize--) | Hämtar YStrikeoutSize‑värdet. |
| [getYSubscriptXOffset()](#getYSubscriptXOffset--) | Hämtar YSubscriptXOffset‑värdet. |
| [getYSubscriptXSize()](#getYSubscriptXSize--) | Hämtar YSubscriptXSize‑värdet. |
| [getYSubscriptYOffset()](#getYSubscriptYOffset--) | Hämtar YSubscriptYOffset‑värdet. |
| [getYSubscriptYSize()](#getYSubscriptYSize--) | Hämtar YSubscriptYSize‑värdet. |
| [getYSuperscriptXOffset()](#getYSuperscriptXOffset--) | Hämtar YSuperscriptXOffset‑värdet. |
| [getYSuperscriptXSize()](#getYSuperscriptXSize--) | Hämtar YSuperscriptXSize‑värdet. |
| [getYSuperscriptYOffset()](#getYSuperscriptYOffset--) | Hämtar YSuperscriptYOffset‑värdet. |
| [getYSuperscriptYSize()](#getYSuperscriptYSize--) | Hämtar YSuperscriptYSize‑värdet. |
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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAchVendId() {#getAchVendId--}
```
public byte[] getAchVendId()
```


Hämtar AchVendId‑värdet.

**Returns:**
byte[] - AchVendId‑värdet.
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


Innehåller information om naturen av teckensnittsmönstren.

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
int - informationen.
### getFSType() {#getFSType--}
```
public int getFSType()
```


Hämtar FSType‑värdet.

--------------------

Indikerar licensrättigheter för inbäddning av teckensnittet.

**Returns:**
int - FSType‑värdet.
### getLicenseFlags() {#getLicenseFlags--}
```
public LicenseFlags getLicenseFlags()
```


Hämtar inbäddade flaggor (fsType) i objektrepresentationen.

**Returns:**
[LicenseFlags](../../com.aspose.font/licenseflags) - Embedded flags.
### getOffset() {#getOffset--}
```
public long getOffset()
```


Hämtar förskjutning från början av sfnt.

**Returns:**
long - Förskjutning från början av sfnt.
### getPanose() {#getPanose--}
```
public byte[] getPanose()
```


Denna serie på 10 byte med tal används för att beskriva de visuella egenskaperna hos ett givet typsnitt. Dessa egenskaper används sedan för att associera typsnittet med andra typsnitt med liknande utseende men med olika namn.

**Returns:**
byte[] - De visuella egenskaperna hos ett givet typsnitt.
### getSCapHeight() {#getSCapHeight--}
```
public short getSCapHeight()
```


Hämtar SCapHeight‑värdet.

**Returns:**
short - SCapHeight‑värde.
### getSFamilyClass() {#getSFamilyClass--}
```
public short getSFamilyClass()
```


Denna parameter är en klassificering av teckensnittsfamiljens design. Teckensnittsklassen och teckensnittsubklassen är registrerade värden som tilldelas av IBM till varje teckensnittsfamilj. Parametern är avsedd för att användas vid val av ett alternativt teckensnitt när det begärda teckensnittet inte är tillgängligt.

**Returns:**
short - Klassificering av teckensnittsfamiljens design.
### getSTypoAscender() {#getSTypoAscender--}
```
public short getSTypoAscender()
```


Hämtar STypoAscender‑värdet.

**Returns:**
short - STypoAscender‑värde.
### getSTypoDescender() {#getSTypoDescender--}
```
public short getSTypoDescender()
```


Hämtar STypoDescender‑värdet.

**Returns:**
short - STypoDescender‑värde.
### getSTypoLineGap() {#getSTypoLineGap--}
```
public short getSTypoLineGap()
```


Hämtar STypoLineGap‑värdet.

**Returns:**
short - STypoLineGap‑värde.
### getSXHeight() {#getSXHeight--}
```
public short getSXHeight()
```


Hämtar SXHeight‑värdet.

**Returns:**
short - SXHeight‑värde.
### getSupportedTableVersions() {#getSupportedTableVersions--}
```
public int[] getSupportedTableVersions()
```


Hämtar stödjade versioner av OS/2‑tabellen.

**Returns:**
int[] - Stödda versioner av OS/2‑tabellen.
### getTag() {#getTag--}
```
public static String getTag()
```


Hämtar tabelltagg.

**Returns:**
java.lang.String - Tabelltagg.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


Referens till TTF-tabellens lagringsplats.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### getULCodePageRange() {#getULCodePageRange--}
```
public long[] getULCodePageRange()
```


Hämtar ULCodePageRange‑värdet.

**Returns:**
long[] - ULCodePageRange‑värde.
### getULUnicodeRange() {#getULUnicodeRange--}
```
public long[] getULUnicodeRange()
```


Hämtar ULUnicodeRange‑värdet.

**Returns:**
long[] - ULUnicodeRange‑värde.
### getUSBreakChar() {#getUSBreakChar--}
```
public int getUSBreakChar()
```


Hämtar USBreakChar‑värdet.

**Returns:**
int - USBreakChar‑värde.
### getUSDefaultChar() {#getUSDefaultChar--}
```
public int getUSDefaultChar()
```


Hämtar USDefaultChar‑värdet.

**Returns:**
int - USDefaultChar‑värde.
### getUSFirstCharIndex() {#getUSFirstCharIndex--}
```
public int getUSFirstCharIndex()
```


Hämtar USFirstCharIndex‑värdet.

**Returns:**
int - USFirstCharIndex‑värde.
### getUSLastCharIndex() {#getUSLastCharIndex--}
```
public int getUSLastCharIndex()
```


Hämtar USLastCharIndex‑värdet.

**Returns:**
int - USLastCharIndex‑värde.
### getUSLowerOpticalPointSize() {#getUSLowerOpticalPointSize--}
```
public int getUSLowerOpticalPointSize()
```


Hämtar USLowerOpticalPointSize‑värdet.

**Returns:**
int - USLowerOpticalPointSize‑värdet.
### getUSMaxContext() {#getUSMaxContext--}
```
public int getUSMaxContext()
```


Hämtar USMaxContext‑värdet.

**Returns:**
int - UsMaxContext‑värde.
### getUSUpperOpticalPointSize() {#getUSUpperOpticalPointSize--}
```
public int getUSUpperOpticalPointSize()
```


Hämtar USUpperOpticalPointSize‑värdet.

**Returns:**
int - USUpperOpticalPointSize‑värdet.
### getUSWeightClass() {#getUSWeightClass--}
```
public int getUSWeightClass()
```


Indikerar den visuella vikten (grad av svarthet eller tjocklek på strecken) för tecknen i teckensnittet.

**Returns:**
int - Den visuella vikten (grad av mörkhet eller tjocklek på strecken) för tecknen i typsnittet.
### getUSWidthClass() {#getUSWidthClass--}
```
public int getUSWidthClass()
```


Indikerar en relativ förändring från det normala bildförhållandet (bredd‑till‑höjd‑förhållande) enligt vad en teckensnittdesigner specificerat för glyferna i ett teckensnitt.

**Returns:**
int - En relativ förändring från det normala bildförhållandet (bredd‑till‑höjd‑förhållande) som specificerats av en teckensnittsdesigner för glyferna i ett typsnitt.
### getUSWinAscent() {#getUSWinAscent--}
```
public int getUSWinAscent()
```


Hämtar USWinAscent‑värdet.

**Returns:**
int - USWinAscent‑värde.
### getUSWinDescent() {#getUSWinDescent--}
```
public int getUSWinDescent()
```


Hämtar USWinDescent‑värdet.

**Returns:**
int - USWinDescent‑värde.
### getVersion() {#getVersion--}
```
public int getVersion()
```


Hämtar Version‑värdet.

**Returns:**
int - Versionsvärde.
### getXAvgCharWidth() {#getXAvgCharWidth--}
```
public short getXAvgCharWidth()
```


Hämtar parametern för genomsnittlig teckenbredd.

**Returns:**
short - Parameter för genomsnittlig teckenbredd.
### getYStrikeoutPosition() {#getYStrikeoutPosition--}
```
public short getYStrikeoutPosition()
```


Hämtar YStrikeoutPosition‑värdet.

**Returns:**
kort - YStrikeoutPosition värde.
### getYStrikeoutSize() {#getYStrikeoutSize--}
```
public short getYStrikeoutSize()
```


Hämtar YStrikeoutSize‑värdet.

**Returns:**
kort - YStrikeoutSize värde.
### getYSubscriptXOffset() {#getYSubscriptXOffset--}
```
public short getYSubscriptXOffset()
```


Hämtar YSubscriptXOffset‑värdet.

**Returns:**
kort - YSubscriptXOffset värde.
### getYSubscriptXSize() {#getYSubscriptXSize--}
```
public short getYSubscriptXSize()
```


Hämtar YSubscriptXSize‑värdet.

**Returns:**
kort - YSubscriptXSize värde.
### getYSubscriptYOffset() {#getYSubscriptYOffset--}
```
public short getYSubscriptYOffset()
```


Hämtar YSubscriptYOffset‑värdet.

**Returns:**
kort - YSubscriptYOffset värde.
### getYSubscriptYSize() {#getYSubscriptYSize--}
```
public short getYSubscriptYSize()
```


Hämtar YSubscriptYSize‑värdet.

**Returns:**
kort - YSubscriptYSize värde.
### getYSuperscriptXOffset() {#getYSuperscriptXOffset--}
```
public short getYSuperscriptXOffset()
```


Hämtar YSuperscriptXOffset‑värdet.

**Returns:**
kort - YSuperscriptXOffset värde.
### getYSuperscriptXSize() {#getYSuperscriptXSize--}
```
public short getYSuperscriptXSize()
```


Hämtar YSuperscriptXSize‑värdet.

**Returns:**
kort - YSuperscriptXSize värde.
### getYSuperscriptYOffset() {#getYSuperscriptYOffset--}
```
public short getYSuperscriptYOffset()
```


Hämtar YSuperscriptYOffset‑värdet.

**Returns:**
kort - YSuperscriptYOffset värde.
### getYSuperscriptYSize() {#getYSuperscriptYSize--}
```
public short getYSuperscriptYSize()
```


Hämtar YSuperscriptYSize‑värdet.

**Returns:**
kort - YSuperscriptYSize värde.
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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

