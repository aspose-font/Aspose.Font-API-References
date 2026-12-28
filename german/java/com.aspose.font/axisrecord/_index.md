---
title: "AxisRecord"
second_title: "Aspose.Font für Java API‑Referenz"
description: "Stellt die Axis‑Record‑Struktur dar."
type: docs
weight: 10
url: /de/java/com.aspose.font/axisrecord/
---
**Inheritance:**
java.lang.Object
```
public class AxisRecord
```

Stellt die Struktur des Axis Record dar. Spec: Der Axis Record liefert Informationen über eine einzelne Design-Achse.
## Konstruktoren

| Konstruktor | Beschreibung |
| --- | --- |
| [AxisRecord(String tag, int axisNameId, int axisOrdering)](#AxisRecord-java.lang.String-int-int-) | Konstruktor |
## Methoden

| Methode | Beschreibung |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAxisNameId()](#getAxisNameId--) | Gibt das Feld axisNameID zurück. |
| [getAxisOrdering()](#getAxisOrdering--) | Gibt das Feld axisOrdering zurück. |
| [getClass()](#getClass--) |  |
| [getTag()](#getTag--) | Gibt ein Tag zurück, das die Achse der Design-Variation identifiziert. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### AxisRecord(String tag, int axisNameId, int axisOrdering) {#AxisRecord-java.lang.String-int-int-}
```
public AxisRecord(String tag, int axisNameId, int axisOrdering)
```


Konstruktor

**Parameters:**
| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| tag | java.lang.String | Tag, spec: Ein Tag, das die Achse der Design-Variation identifiziert |
| axisNameId | int | Die Namens-ID für Einträge in der 'name'-Tabelle, die eine Anzeigekette für diese Achse bereitstellen |
| axisOrdering | int | Der Wert, den Anwendungen verwenden können, um die primäre Sortierung von Schriftartnamen zu bestimmen oder um Labels beim Zusammenstellen von Familien- oder Schriftartnamen zu ordnen. |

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
### getAxisNameId() {#getAxisNameId--}
```
public int getAxisNameId()
```


Gibt das Feld axisNameID zurück. Spec: Das Feld axisNameID liefert eine Namens-ID, die verwendet werden kann, um Zeichenketten aus der 'name'-Tabelle zu erhalten, die zur Bezeichnung der Achse in Benutzeroberflächen von Anwendungen genutzt werden können.

**Returns:**
int - Das Feld axisNameID.
### getAxisOrdering() {#getAxisOrdering--}
```
public int getAxisOrdering()
```


Gibt das Feld axisOrdering zurück. Spec: Ein Wert, den Anwendungen verwenden können, um die primäre Sortierung von Schriftartnamen zu bestimmen oder um Labels beim Zusammenstellen von Familien- oder Schriftartnamen zu ordnen.

**Returns:**
int - Das Feld axisOrdering.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getTag() {#getTag--}
```
public String getTag()
```


Gibt ein Tag zurück, das die Achse der Design-Variation identifiziert. Spec: Jeder Axis Record hat ein Tag, das die Achse bezeichnet. Tag-Werte müssen den in der OpenType Design-Variation Axis Tag Registry beschriebenen Regeln für Achsen-Tags entsprechen.

**Returns:**
java.lang.String - Ein Tag, das die Achse der Design-Variation identifiziert.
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

