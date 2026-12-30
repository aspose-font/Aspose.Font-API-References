---
title: "TtfOs2Table"
second_title: "Referencia de API de Aspose.Font para Java"
description: "Representa la tabla OS/2 del archivo de fuente TTF."
type: docs
weight: 115
url: /es/java/com.aspose.font/ttfos2table/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.TtfTableBase](../../com.aspose.font/ttftablebase)
```
public class TtfOs2Table extends TtfTableBase
```

Representa la tabla "OS/2" del archivo de fuente TTF.
## Métodos

| Método | Descripción |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAchVendId()](#getAchVendId--) | Obtiene el valor AchVendId. |
| [getClass()](#getClass--) |  |
| [getFSSelection()](#getFSSelection--) | Contiene información sobre la naturaleza de los patrones de fuente. |
| [getFSType()](#getFSType--) | Obtiene el valor FSType. |
| [getLicenseFlags()](#getLicenseFlags--) | Obtiene una bandera incrustada (fsType) en la representación del objeto. |
| [getOffset()](#getOffset--) | Obtiene el desplazamiento desde el comienzo de sfnt. |
| [getPanose()](#getPanose--) | Esta serie de 10 bytes de números se utiliza para describir las características visuales de una tipografía dada. |
| [getSCapHeight()](#getSCapHeight--) | Obtiene el valor SCapHeight. |
| [getSFamilyClass()](#getSFamilyClass--) | Este parámetro es una clasificación del diseño de la familia tipográfica. |
| [getSTypoAscender()](#getSTypoAscender--) | Obtiene el valor STypoAscender. |
| [getSTypoDescender()](#getSTypoDescender--) | Obtiene el valor STypoDescender. |
| [getSTypoLineGap()](#getSTypoLineGap--) | Obtiene el valor STypoLineGap. |
| [getSXHeight()](#getSXHeight--) | Obtiene el valor SXHeight. |
| [getSupportedTableVersions()](#getSupportedTableVersions--) | Obtiene las versiones compatibles de la tabla OS/2. |
| [getTag()](#getTag--) | Obtiene la etiqueta de tabla. |
| [getTtfTables()](#getTtfTables--) | Referencia al repositorio de tabla TTF. |
| [getULCodePageRange()](#getULCodePageRange--) | Obtiene el valor ULCodePageRange. |
| [getULUnicodeRange()](#getULUnicodeRange--) | Obtiene el valor ULUnicodeRange. |
| [getUSBreakChar()](#getUSBreakChar--) | Obtiene el valor USBreakChar. |
| [getUSDefaultChar()](#getUSDefaultChar--) | Obtiene el valor USDefaultChar. |
| [getUSFirstCharIndex()](#getUSFirstCharIndex--) | Obtiene el valor USFirstCharIndex. |
| [getUSLastCharIndex()](#getUSLastCharIndex--) | Obtiene el valor USLastCharIndex. |
| [getUSLowerOpticalPointSize()](#getUSLowerOpticalPointSize--) | Obtiene el valor USLowerOpticalPointSize. |
| [getUSMaxContext()](#getUSMaxContext--) | Obtiene el valor USMaxContext. |
| [getUSUpperOpticalPointSize()](#getUSUpperOpticalPointSize--) | Obtiene el valor USUpperOpticalPointSize. |
| [getUSWeightClass()](#getUSWeightClass--) | Indica el peso visual (grado de oscuridad o grosor de los trazos) de los caracteres en la fuente. |
| [getUSWidthClass()](#getUSWidthClass--) | Indica un cambio relativo respecto a la proporción de aspecto normal (relación ancho/alto) según lo especificado por el diseñador de fuentes para los glifos en una fuente. |
| [getUSWinAscent()](#getUSWinAscent--) | Obtiene el valor USWinAscent. |
| [getUSWinDescent()](#getUSWinDescent--) | Obtiene el valor USWinDescent. |
| [getVersion()](#getVersion--) | Obtiene el valor Version. |
| [getXAvgCharWidth()](#getXAvgCharWidth--) | Obtiene el parámetro Ancho Promedio de Carácter. |
| [getYStrikeoutPosition()](#getYStrikeoutPosition--) | Obtiene el valor YStrikeoutPosition. |
| [getYStrikeoutSize()](#getYStrikeoutSize--) | Obtiene el valor YStrikeoutSize. |
| [getYSubscriptXOffset()](#getYSubscriptXOffset--) | Obtiene el valor YSubscriptXOffset. |
| [getYSubscriptXSize()](#getYSubscriptXSize--) | Obtiene el valor YSubscriptXSize. |
| [getYSubscriptYOffset()](#getYSubscriptYOffset--) | Obtiene el valor YSubscriptYOffset. |
| [getYSubscriptYSize()](#getYSubscriptYSize--) | Obtiene el valor YSubscriptYSize. |
| [getYSuperscriptXOffset()](#getYSuperscriptXOffset--) | Obtiene el valor YSuperscriptXOffset. |
| [getYSuperscriptXSize()](#getYSuperscriptXSize--) | Obtiene el valor YSuperscriptXSize. |
| [getYSuperscriptYOffset()](#getYSuperscriptYOffset--) | Obtiene el valor YSuperscriptYOffset. |
| [getYSuperscriptYSize()](#getYSuperscriptYSize--) | Obtiene el valor YSuperscriptYSize. |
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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAchVendId() {#getAchVendId--}
```
public byte[] getAchVendId()
```


Obtiene el valor AchVendId.

**Returns:**
byte[] - valor AchVendId.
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


Contiene información sobre la naturaleza de los patrones de fuente.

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
int - La información.
### getFSType() {#getFSType--}
```
public int getFSType()
```


Obtiene el valor FSType.

--------------------

Indica los derechos de licencia de incrustación de fuentes para la Fuente.

**Returns:**
int - valor FSType.
### getLicenseFlags() {#getLicenseFlags--}
```
public LicenseFlags getLicenseFlags()
```


Obtiene una bandera incrustada (fsType) en la representación del objeto.

**Returns:**
[LicenseFlags](../../com.aspose.font/licenseflags) - Embedded flags.
### getOffset() {#getOffset--}
```
public long getOffset()
```


Obtiene el desplazamiento desde el comienzo de sfnt.

**Returns:**
long - Desplazamiento desde el comienzo de sfnt.
### getPanose() {#getPanose--}
```
public byte[] getPanose()
```


Esta serie de 10 bytes se utiliza para describir las características visuales de una tipografía dada. Estas características se usan luego para asociar la fuente con otras fuentes de apariencia similar que tienen nombres diferentes.

**Returns:**
byte[] - Las características visuales de una tipografía dada.
### getSCapHeight() {#getSCapHeight--}
```
public short getSCapHeight()
```


Obtiene el valor SCapHeight.

**Returns:**
short - valor SCapHeight.
### getSFamilyClass() {#getSFamilyClass--}
```
public short getSFamilyClass()
```


Este parámetro es una clasificación del diseño de la familia tipográfica. La clase de fuente y la subclase de fuente son valores registrados asignados por IBM a cada familia tipográfica. Este parámetro está destinado a usarse para seleccionar una fuente alternativa cuando la fuente solicitada no está disponible.

**Returns:**
short - Clasificación del diseño de la familia tipográfica.
### getSTypoAscender() {#getSTypoAscender--}
```
public short getSTypoAscender()
```


Obtiene el valor STypoAscender.

**Returns:**
short - valor STypoAscender.
### getSTypoDescender() {#getSTypoDescender--}
```
public short getSTypoDescender()
```


Obtiene el valor STypoDescender.

**Returns:**
short - valor STypoDescender.
### getSTypoLineGap() {#getSTypoLineGap--}
```
public short getSTypoLineGap()
```


Obtiene el valor STypoLineGap.

**Returns:**
short - valor STypoLineGap.
### getSXHeight() {#getSXHeight--}
```
public short getSXHeight()
```


Obtiene el valor SXHeight.

**Returns:**
short - valor SXHeight.
### getSupportedTableVersions() {#getSupportedTableVersions--}
```
public int[] getSupportedTableVersions()
```


Obtiene las versiones compatibles de la tabla OS/2.

**Returns:**
int[] - Versiones compatibles de la tabla OS/2.
### getTag() {#getTag--}
```
public static String getTag()
```


Obtiene la etiqueta de tabla.

**Returns:**
java.lang.String - etiqueta de tabla.
### getTtfTables() {#getTtfTables--}
```
public TtfTableRepository getTtfTables()
```


Referencia al repositorio de tabla TTF.

**Returns:**
[TtfTableRepository](../../com.aspose.font/ttftablerepository) - Reference to TTF table repository.
### getULCodePageRange() {#getULCodePageRange--}
```
public long[] getULCodePageRange()
```


Obtiene el valor ULCodePageRange.

**Returns:**
long[] - valor ULCodePageRange.
### getULUnicodeRange() {#getULUnicodeRange--}
```
public long[] getULUnicodeRange()
```


Obtiene el valor ULUnicodeRange.

**Returns:**
long[] - valor ULUnicodeRange.
### getUSBreakChar() {#getUSBreakChar--}
```
public int getUSBreakChar()
```


Obtiene el valor USBreakChar.

**Returns:**
int - USBreakChar valor.
### getUSDefaultChar() {#getUSDefaultChar--}
```
public int getUSDefaultChar()
```


Obtiene el valor USDefaultChar.

**Returns:**
int - USDefaultChar valor.
### getUSFirstCharIndex() {#getUSFirstCharIndex--}
```
public int getUSFirstCharIndex()
```


Obtiene el valor USFirstCharIndex.

**Returns:**
int - USFirstCharIndex valor.
### getUSLastCharIndex() {#getUSLastCharIndex--}
```
public int getUSLastCharIndex()
```


Obtiene el valor USLastCharIndex.

**Returns:**
int - USLastCharIndex valor.
### getUSLowerOpticalPointSize() {#getUSLowerOpticalPointSize--}
```
public int getUSLowerOpticalPointSize()
```


Obtiene el valor USLowerOpticalPointSize.

**Returns:**
int - El USLowerOpticalPointSize valor.
### getUSMaxContext() {#getUSMaxContext--}
```
public int getUSMaxContext()
```


Obtiene el valor USMaxContext.

**Returns:**
int - UsMaxContext valor.
### getUSUpperOpticalPointSize() {#getUSUpperOpticalPointSize--}
```
public int getUSUpperOpticalPointSize()
```


Obtiene el valor USUpperOpticalPointSize.

**Returns:**
int - El USUpperOpticalPointSize valor.
### getUSWeightClass() {#getUSWeightClass--}
```
public int getUSWeightClass()
```


Indica el peso visual (grado de oscuridad o grosor de los trazos) de los caracteres en la fuente.

**Returns:**
int - El peso visual (grado de negrura o grosor de los trazos) de los caracteres en el Font.
### getUSWidthClass() {#getUSWidthClass--}
```
public int getUSWidthClass()
```


Indica un cambio relativo respecto a la proporción de aspecto normal (relación ancho/alto) según lo especificado por el diseñador de fuentes para los glifos en una fuente.

**Returns:**
int - Un cambio relativo respecto a la relación de aspecto normal (relación ancho/alto) según lo especificado por un diseñador de tipografía para los glifos en un Font.
### getUSWinAscent() {#getUSWinAscent--}
```
public int getUSWinAscent()
```


Obtiene el valor USWinAscent.

**Returns:**
int - USWinAscent valor.
### getUSWinDescent() {#getUSWinDescent--}
```
public int getUSWinDescent()
```


Obtiene el valor USWinDescent.

**Returns:**
int - USWinDescent valor.
### getVersion() {#getVersion--}
```
public int getVersion()
```


Obtiene el valor Version.

**Returns:**
int - Versión valor.
### getXAvgCharWidth() {#getXAvgCharWidth--}
```
public short getXAvgCharWidth()
```


Obtiene el parámetro Ancho Promedio de Carácter.

**Returns:**
short - El parámetro Ancho Medio de Carácter.
### getYStrikeoutPosition() {#getYStrikeoutPosition--}
```
public short getYStrikeoutPosition()
```


Obtiene el valor YStrikeoutPosition.

**Returns:**
short - YStrikeoutPosition valor.
### getYStrikeoutSize() {#getYStrikeoutSize--}
```
public short getYStrikeoutSize()
```


Obtiene el valor YStrikeoutSize.

**Returns:**
short - YStrikeoutSize valor.
### getYSubscriptXOffset() {#getYSubscriptXOffset--}
```
public short getYSubscriptXOffset()
```


Obtiene el valor YSubscriptXOffset.

**Returns:**
short - YSubscriptXOffset valor.
### getYSubscriptXSize() {#getYSubscriptXSize--}
```
public short getYSubscriptXSize()
```


Obtiene el valor YSubscriptXSize.

**Returns:**
short - YSubscriptXSize valor.
### getYSubscriptYOffset() {#getYSubscriptYOffset--}
```
public short getYSubscriptYOffset()
```


Obtiene el valor YSubscriptYOffset.

**Returns:**
short - YSubscriptYOffset valor.
### getYSubscriptYSize() {#getYSubscriptYSize--}
```
public short getYSubscriptYSize()
```


Obtiene el valor YSubscriptYSize.

**Returns:**
short - YSubscriptYSize valor.
### getYSuperscriptXOffset() {#getYSuperscriptXOffset--}
```
public short getYSuperscriptXOffset()
```


Obtiene el valor YSuperscriptXOffset.

**Returns:**
short - YSuperscriptXOffset valor.
### getYSuperscriptXSize() {#getYSuperscriptXSize--}
```
public short getYSuperscriptXSize()
```


Obtiene el valor YSuperscriptXSize.

**Returns:**
short - YSuperscriptXSize valor.
### getYSuperscriptYOffset() {#getYSuperscriptYOffset--}
```
public short getYSuperscriptYOffset()
```


Obtiene el valor YSuperscriptYOffset.

**Returns:**
short - YSuperscriptYOffset valor.
### getYSuperscriptYSize() {#getYSuperscriptYSize--}
```
public short getYSuperscriptYSize()
```


Obtiene el valor YSuperscriptYSize.

**Returns:**
short - YSuperscriptYSize valor.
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
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

