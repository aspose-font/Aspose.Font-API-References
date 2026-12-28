---
title: "TtfToCffConversionOptions"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt Optionen zum Konvertieren einer TrueType-Schrift in das CFF-Format dar."
type: docs
weight: 121
url: /de/java/com.aspose.font/ttftocffconversionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.ConversionOptions](../../com.aspose.font/conversionoptions)
```
public class TtfToCffConversionOptions extends ConversionOptions
```

Stellt Optionen zum Konvertieren einer TrueType-Schrift in das CFF-Format dar.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [TtfToCffConversionOptions()](#TtfToCffConversionOptions--) |  |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCffFontName()](#getCffFontName--) | Gibt den Namen der CFF‑Schrift zurück, die beim Konvertieren einer TrueType‑Schrift in CFF erstellt wird. |
| [getClass()](#getClass--) |  |
| [getGenerateCIDKeyedFont()](#getGenerateCIDKeyedFont--) | Zeigt, ob beim Konvertieren einer TrueType‑Schrift in CFF eine CID‑basierte CFF‑Schrift erzeugt werden soll. |
| [getOrdering()](#getOrdering--) | Gibt die Ordering‑Komponente des ROS‑Operators (Registry, Ordering, Supplement) für die erzeugte CID‑basierte CFF‑Schrift zurück. |
| [getRegistry()](#getRegistry--) | Gibt die Registry‑Komponente des ROS‑Operators (Registry, Ordering, Supplement) für die erzeugte CID‑basierte CFF‑Schrift zurück. |
| [getSupplement()](#getSupplement--) | Gibt die Supplement‑Komponente des ROS‑Operators (Registry, Ordering, Supplement) für die erzeugte CID‑basierte CFF‑Schrift zurück. |
| [getUpdateStringsStrategy()](#getUpdateStringsStrategy--) | Gibt die Strategie zurück, die zum Aktualisieren von Strings in der CFF‑String‑INDEX‑Struktur beim Konvertieren einer Schrift von TTF nach CFF verwendet wird. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCffFontName(String value)](#setCffFontName-java.lang.String-) | Gibt den Namen der CFF‑Schrift an, die beim Konvertieren einer TrueType‑Schrift in CFF erstellt wird. |
| [setGenerateCIDKeyedFont(boolean value)](#setGenerateCIDKeyedFont-boolean-) | Gibt an, ob beim Konvertieren einer TrueType‑Schrift in CFF eine CID‑basierte CFF‑Schrift erzeugt werden soll. |
| [setOrdering(String value)](#setOrdering-java.lang.String-) | Gibt die Ordering‑Komponente des ROS‑Operators (Registry, Ordering, Supplement) für die erzeugte CID‑basierte CFF‑Schrift an. |
| [setRegistry(String value)](#setRegistry-java.lang.String-) | Gibt die Registry‑Komponente des ROS (Registry, Ordering, Supplement)-Operators für die erzeugte CID‑basierte CFF‑Schriftart an. |
| [setSupplement(int value)](#setSupplement-int-) | Gibt die Supplement‑Komponente des ROS (Registry, Ordering, Supplement)-Operators für die erzeugte CID‑basierte CFF‑Schriftart an. |
| [setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)](#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-) | Gibt die Strategie an, die zum Aktualisieren von Zeichenketten in der CFF String INDEX‑Struktur beim Konvertieren der Schrift von TTF nach CFF‑Format verwendet wird. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfToCffConversionOptions() {#TtfToCffConversionOptions--}
```
public TtfToCffConversionOptions()
```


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
### getCffFontName() {#getCffFontName--}
```
public String getCffFontName()
```


Gibt den Namen der CFF‑Schriftart zurück, die beim Konvertieren einer TrueType‑Schriftart in CFF erstellt wird. Ist er leer, wird der Name der ursprünglichen TrueType‑Schriftart verwendet.

**Returns:**
java.lang.String
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getGenerateCIDKeyedFont() {#getGenerateCIDKeyedFont--}
```
public boolean getGenerateCIDKeyedFont()
```


Zeigt, ob beim Konvertieren einer TrueType‑Schriftart in CFF eine CID‑basierte CFF‑Schriftart erzeugt werden soll. Wenn true, wird eine CID‑basierte CFF‑Schriftart erzeugt, die bis zu 65.535 Glyphen der ursprünglichen TrueType‑Schriftart beibehält, jedoch ohne Kodierungsinformationen. Wenn false, wird eine reguläre CFF‑Schriftart erzeugt, die Kodierungsinformationen beibehält, jedoch die Anzahl der kodierten Glyphen auf 255 begrenzt. Der Standardwert ist true.

**Returns:**
boolean
### getOrdering() {#getOrdering--}
```
public String getOrdering()
```


Gibt die Ordering‑Komponente des ROS (Registry, Ordering, Supplement)-Operators für die erzeugte CID‑basierte CFF‑Schriftart zurück. Dieser Wert wird nur verwendet, wenn \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() true ist. Der Standardwert ist "Identity".

**Returns:**
java.lang.String
### getRegistry() {#getRegistry--}
```
public String getRegistry()
```


Gibt die Registry‑Komponente des ROS (Registry, Ordering, Supplement)-Operators für die erzeugte CID‑basierte CFF‑Schriftart zurück. Dieser Wert wird nur verwendet, wenn \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() true ist. Der Standardwert ist "Adobe".

**Returns:**
java.lang.String
### getSupplement() {#getSupplement--}
```
public int getSupplement()
```


Gibt die Supplement‑Komponente des ROS (Registry, Ordering, Supplement)-Operators für die erzeugte CID‑basierte CFF‑Schriftart zurück. Dieser Wert wird nur verwendet, wenn \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() true ist. Der Standardwert ist 0.

**Returns:**
int
### getUpdateStringsStrategy() {#getUpdateStringsStrategy--}
```
public CffUpdateStringIndexStrategy getUpdateStringsStrategy()
```


Gibt die Strategie zurück, die zum Aktualisieren von Zeichenketten in der CFF String INDEX‑Struktur beim Konvertieren der Schrift von TTF nach CFF‑Format verwendet wird. Die Option [CffUpdateStringIndexStrategy.SearchForDuplicates](../../com.aspose.font/cffupdatestringindexstrategy\#SearchForDuplicates) wird standardmäßig verwendet.

**Returns:**
[CffUpdateStringIndexStrategy](../../com.aspose.font/cffupdatestringindexstrategy)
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




### setCffFontName(String value) {#setCffFontName-java.lang.String-}
```
public void setCffFontName(String value)
```


Gibt den Namen der CFF‑Schriftart an, die beim Konvertieren einer TrueType‑Schriftart in CFF erstellt wird. Ist er leer, wird der Name der ursprünglichen TrueType‑Schriftart verwendet.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### setGenerateCIDKeyedFont(boolean value) {#setGenerateCIDKeyedFont-boolean-}
```
public void setGenerateCIDKeyedFont(boolean value)
```


Gibt an, ob beim Konvertieren einer TrueType‑Schriftart in CFF eine CID‑basierte CFF‑Schriftart erzeugt werden soll. Wenn true, wird eine CID‑basierte CFF‑Schriftart erzeugt, die bis zu 65.535 Glyphen der ursprünglichen TrueType‑Schriftart beibehält, jedoch ohne Kodierungsinformationen. Wenn false, wird eine reguläre CFF‑Schriftart erzeugt, die Kodierungsinformationen beibehält, jedoch die Anzahl der kodierten Glyphen auf 255 begrenzt. Der Standardwert ist true.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | boolean |  |

### setOrdering(String value) {#setOrdering-java.lang.String-}
```
public void setOrdering(String value)
```


Gibt die Ordering‑Komponente des ROS (Registry, Ordering, Supplement)-Operators für die erzeugte CID‑basierte CFF‑Schriftart an. Dieser Wert wird nur verwendet, wenn \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() true ist. Der Standardwert ist "Identity".

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### setRegistry(String value) {#setRegistry-java.lang.String-}
```
public void setRegistry(String value)
```


Gibt die Registry‑Komponente des ROS (Registry, Ordering, Supplement)-Operators für die erzeugte CID‑basierte CFF‑Schriftart an. Dieser Wert wird nur verwendet, wenn \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() true ist. Der Standardwert ist "Adobe".

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | java.lang.String |  |

### setSupplement(int value) {#setSupplement-int-}
```
public void setSupplement(int value)
```


Gibt die Supplement‑Komponente des ROS (Registry, Ordering, Supplement)-Operators für die erzeugte CID‑basierte CFF‑Schriftart an. Dieser Wert wird nur verwendet, wenn \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() true ist. Der Standardwert ist 0.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | int |  |

### setUpdateStringsStrategy(CffUpdateStringIndexStrategy value) {#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-}
```
public void setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)
```


Gibt die Strategie an, die zum Aktualisieren von Zeichenketten in der CFF String INDEX‑Struktur beim Konvertieren der Schrift von TTF nach CFF‑Format verwendet wird.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| value | [CffUpdateStringIndexStrategy](../../com.aspose.font/cffupdatestringindexstrategy) |  |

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

