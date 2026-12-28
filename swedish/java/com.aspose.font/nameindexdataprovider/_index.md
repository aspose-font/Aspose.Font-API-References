---
title: "NameIndexDataProvider"
second_title: "Aspose.Font för Java API-referens"
description: "Tillhandahåller inställningar gemensamma för CFF-teckensnitt."
type: docs
weight: 71
url: /sv/java/com.aspose.font/nameindexdataprovider/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
[com.aspose.font.ICffIndexDataProvider](../../com.aspose.font/icffindexdataprovider)
```
public abstract class NameIndexDataProvider implements ICffIndexDataProvider
```

Tillhandahåller inställningar gemensamma för CFF-teckensnitt.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [NameIndexDataProvider()](#NameIndexDataProvider--) |  |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [addName(String name)](#addName-java.lang.String-) | Lägger till ett fontnamn i Name INDEX‑strukturen. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [get(int index)](#get-int-) | Hämtar fontnamnet på det angivna indexet. |
| [getClass()](#getClass--) |  |
| [getCount()](#getCount--) | Hämtar antalet objekt i CFF INDEX‑strukturen. |
| [getName(int index)](#getName-int-) | Hämtar namnet på fonten på det angivna indexet. |
| [getRawBytes()](#getRawBytes--) | Hämtar alla byte i CFF INDEX‑strukturen. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [removeName(int index)](#removeName-int-) | Tar bort namnet på det angivna indexet. |
| [set(int index, String name)](#set-int-java.lang.String-) | Anger fontnamnet på det angivna indexet. |
| [setName(String name, int index)](#setName-java.lang.String-int-) | Ställer in fontnamnet på det angivna indexet. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### NameIndexDataProvider() {#NameIndexDataProvider--}
```
public NameIndexDataProvider()
```


### addName(String name) {#addName-java.lang.String-}
```
public abstract void addName(String name)
```


Lägger till ett fontnamn i Name INDEX‑strukturen. Använd denna metod med försiktighet eftersom varje fontnamn i CFF Name INDEX‑strukturen måste ha en motsvarande DICT‑struktur i Top DICT‑indexet enligt CFF‑specifikationen.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | java.lang.String |  |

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
### get(int index) {#get-int-}
```
public abstract String get(int index)
```


Hämtar fontnamnet på det angivna indexet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| index | int | Font‑index. |

**Returns:**
java.lang.String - Typsnittsnamn.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getCount() {#getCount--}
```
public abstract int getCount()
```


Hämtar antalet objekt i CFF INDEX‑strukturen.

**Returns:**
int
### getName(int index) {#getName-int-}
```
public abstract String getName(int index)
```


Hämtar namnet på fonten på det angivna indexet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| index | int | Font‑index. |

**Returns:**
java.lang.String - Fontnamnet.
### getRawBytes() {#getRawBytes--}
```
public abstract byte[] getRawBytes()
```


Hämtar alla byte i CFF INDEX‑strukturen.

**Returns:**
byte[] - Byte i CFF INDEX‑strukturen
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




### removeName(int index) {#removeName-int-}
```
public abstract void removeName(int index)
```


Tar bort namnet på det angivna indexet. Använd denna metod med försiktighet eftersom varje fontnamn i CFF Name INDEX‑strukturen måste ha en motsvarande DICT‑struktur i Top DICT‑indexet enligt CFF‑specifikationen.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| index | int | Font‑index. |

### set(int index, String name) {#set-int-java.lang.String-}
```
public abstract void set(int index, String name)
```


Anger fontnamnet på det angivna indexet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| index | int | Font‑index. |
| namn | java.lang.String | Fontnamn. |

### setName(String name, int index) {#setName-java.lang.String-int-}
```
public abstract void setName(String name, int index)
```


Ställer in fontnamnet på det angivna indexet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| namn | java.lang.String | Fontnamn. |
| index | int | Font‑index. |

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

