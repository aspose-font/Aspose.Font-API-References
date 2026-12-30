---
title: "StreamSource"
second_title: "Aspose.Font för Java API-referens"
description: "Definierar ett sätt att få en filström när den behövs."
type: docs
weight: 82
url: /sv/java/com.aspose.font/streamsource/
---
**Inheritance:**
java.lang.Object
```
public abstract class StreamSource
```

Definierar ett sätt att få en filström när den behövs.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [StreamSource()](#StreamSource--) | Initierar stream source-instans. |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [deepClone()](#deepClone--) | Klonar strömkällobjektet. |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFontStream()](#getFontStream--) | Returnerar teckensnittström. |
| [getOffset()](#getOffset--) | Hämtar förskjutning inuti källan. |
| [hashCode()](#hashCode--) |  |
| [mustCloseAfterUse()](#mustCloseAfterUse--) | Arvingarna kan förhindra att strömmen stängs. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setOffset(long value)](#setOffset-long-) | Ställer in förskjutning inuti källan. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### StreamSource() {#StreamSource--}
```
public StreamSource()
```


Initierar stream source-instans.

### deepClone() {#deepClone--}
```
public abstract Object deepClone()
```


Klonar strömkällobjektet.

**Returns:**
java.lang.Object - Kopia av strömkällobjektet.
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFontStream() {#getFontStream--}
```
public abstract InputStream getFontStream()
```


Returnerar teckensnittström.

**Returns:**
java.io.InputStream - Teckensnittström.
### getOffset() {#getOffset--}
```
public long getOffset()
```


Hämtar förskjutning inuti källan.

**Returns:**
long - Förskjutning inuti källan.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### mustCloseAfterUse() {#mustCloseAfterUse--}
```
public boolean mustCloseAfterUse()
```


Arvingarna kan förhindra att strömmen stängs. Returnerar true om strömkällan vill att strömmen ska stängas efter användning. Returnerar annars false.

**Returns:**
boolean - True om strömkällan vill att strömmen ska stängas efter användning, annars false.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setOffset(long value) {#setOffset-long-}
```
public void setOffset(long value)
```


Ställer in förskjutning inuti källan.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | long | Förskjutning inuti källan. |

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

