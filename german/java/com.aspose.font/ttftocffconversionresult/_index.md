---
title: "TtfToCffConversionResult"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt das Ergebnis der Konvertierung einer TrueType-Schrift in das CFF-Format dar."
type: docs
weight: 122
url: /de/java/com.aspose.font/ttftocffconversionresult/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontConversionResult](../../com.aspose.font/fontconversionresult)
```
public class TtfToCffConversionResult extends FontConversionResult
```

Stellt das Ergebnis der Konvertierung einer TrueType-Schrift in das CFF-Format dar.

Enthält die konvertierte CFF-Schrift und zusätzliche Informationen, die spezifisch für die TrueType-zu-CFF-Konvertierung sind.
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getCodeToCidMap()](#getCodeToCidMap--) | Gibt eine Zuordnung zwischen den Zeichen-Codes der Quell-TrueType-Schrift und den CIDs der konvertierten CID-basierten CFF-Schrift zurück. |
| [getFont()](#getFont--) | Gibt die durch den Konvertierungsvorgang erzeugte Schrift zurück. |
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCodeToCidMap() {#getCodeToCidMap--}
```
public Map<Long,Long> getCodeToCidMap()
```


Gibt eine Zuordnung zwischen den Zeichen-Codes der Quell-TrueType-Schrift und den CIDs der konvertierten CID-basierten CFF-Schrift zurück.

Die Zuordnung ist verfügbar, wenn die Schrift in eine CID-basierte CFF-Schrift konvertiert wird.

**Returns:**
java.util.Map<java.lang.Long,java.lang.Long>
### getFont() {#getFont--}
```
public Font getFont()
```


Gibt die durch den Konvertierungsvorgang erzeugte Schrift zurück.

**Returns:**
[Font](../../com.aspose.font/font)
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

