---
title: "TtfFontAdoptionOptions"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Definiert eine Möglichkeit, Schriftarten zu erstellen"
type: docs
weight: 103
url: /de/java/com.aspose.font/ttffontadoptionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontAdoptionOptions](../../com.aspose.font/fontadoptionoptions)
```
public class TtfFontAdoptionOptions extends FontAdoptionOptions
```

Definiert eine Möglichkeit, Schriftarten zu erstellen
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [TtfFontAdoptionOptions()](#TtfFontAdoptionOptions--) | Erstellt ein neues Schriftadoptionsobjekt |
| [TtfFontAdoptionOptions(boolean adoptHinting)](#TtfFontAdoptionOptions-boolean-) | Erstellt ein neues Schriftadoptionsobjekt |
| [TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)](#TtfFontAdoptionOptions-boolean-boolean-) | Erstellt ein neues Schriftadoptionsobjekt |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdoptHinting()](#getAdoptHinting--) | Setzt eine Option, um gängige Hinting-Strukturen bei der Erstellung neuer Schriften zu übernehmen |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [isCopyFontDefinition()](#isCopyFontDefinition--) | Wenn aktiviert, gibt an, dass das FontDefinition-Objekt von der Quellschrift kopiert werden soll. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAdoptHinting(boolean value)](#setAdoptHinting-boolean-) |  |
| [setCopyFontDefinition(boolean copyFontDefinition)](#setCopyFontDefinition-boolean-) | Wenn aktiviert, gibt an, dass das FontDefinition-Objekt von der Quellschrift kopiert werden soll. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfFontAdoptionOptions() {#TtfFontAdoptionOptions--}
```
public TtfFontAdoptionOptions()
```


Erstellt ein neues Schriftadoptionsobjekt

### TtfFontAdoptionOptions(boolean adoptHinting) {#TtfFontAdoptionOptions-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting)
```


Erstellt ein neues Schriftadoptionsobjekt

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| adoptHinting | boolean | Deklariert das Verhalten für den Fall, dass gängige Hinting‑Strukturen während der Erstellung einer neuen Schriftart übernommen werden können; wenn true – müssen die gängigen Hinting‑Strukturen übernommen werden |

### TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition) {#TtfFontAdoptionOptions-boolean-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)
```


Erstellt ein neues Schriftadoptionsobjekt

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| adoptHinting | boolean | Deklariert das Verhalten für den Fall, dass gängige Hinting‑Strukturen während der Erstellung einer neuen Schriftart übernommen werden können; wenn true – müssen die gängigen Hinting‑Strukturen übernommen werden. |
| copyFontDefinition | boolean | Gibt an, dass das FontDefinition‑Objekt von der Originalschriftart kopiert werden soll. |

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
### getAdoptHinting() {#getAdoptHinting--}
```
public boolean getAdoptHinting()
```


Setzt eine Option, um gängige Hinting-Strukturen bei der Erstellung neuer Schriften zu übernehmen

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


Wenn aktiviert, gibt an, dass das FontDefinition‑Objekt von der Quellschriftart kopiert werden soll. Standardmäßig wird das FontDefinition‑Objekt beim Erstellen einer neuen TrueType‑Schriftart aus der Originalschriftart nicht kopiert, da die neu erstellte Schriftart nicht zu 100 % eine Kopie der Originalschriftart ist, was zu einer logischen Inkonsistenz führen kann, wenn die Schriftarten nicht identisch sind, aber ihre FontDefinition‑Objekte es sind. In vielen Szenarien der Schriftartenerstellung ist es jedoch notwendig, FontDefinition‑Informationen aus der Quellschriftart zu speichern, und dieses Flag stellt diese Möglichkeit bereit. Durch das Setzen akzeptieren Sie das Risiko der oben beschriebenen logischen Inkonsistenz. Standardwert ist false.

**Returns:**
boolescher Wert – true, wenn das Kopieren der FontDefinition aktiviert ist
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
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Wert | boolean |  |

### setCopyFontDefinition(boolean copyFontDefinition) {#setCopyFontDefinition-boolean-}
```
public void setCopyFontDefinition(boolean copyFontDefinition)
```


Wenn aktiviert, gibt an, dass das FontDefinition‑Objekt von der Quellschriftart kopiert werden soll. Standardmäßig wird das FontDefinition‑Objekt beim Erstellen einer neuen TrueType‑Schriftart aus der Originalschriftart nicht kopiert, da die neu erstellte Schriftart nicht zu 100 % eine Kopie der Originalschriftart ist, was zu einer logischen Inkonsistenz führen kann, wenn die Schriftarten nicht identisch sind, aber ihre FontDefinition‑Objekte es sind. In vielen Szenarien der Schriftartenerstellung ist es jedoch notwendig, FontDefinition‑Informationen aus der Quellschriftart zu speichern, und dieses Flag stellt diese Möglichkeit bereit. Durch das Setzen akzeptieren Sie das Risiko der oben beschriebenen logischen Inkonsistenz. Standardwert ist false.

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| copyFontDefinition | boolean | der zu setzende Wert |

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

