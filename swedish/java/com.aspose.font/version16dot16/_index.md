---
title: "Version16Dot16"
second_title: "Aspose.Font för Java API-referens"
description: "Representerar Version16Dot16-datatyp"
type: docs
weight: 129
url: /sv/java/com.aspose.font/version16dot16/
---
**Inheritance:**
java.lang.Object

**All Implemented Interfaces:**
java.lang.Cloneable
```
public class Version16Dot16 implements Cloneable
```

Representerar Version16Dot16-datatyp
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [Version16Dot16()](#Version16Dot16--) | Konstruktor |
| [Version16Dot16(int majorNumber, int minorNumber)](#Version16Dot16-int-int-) | Konstruktor |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [clone()](#clone--) | Skapa en kopia av objektet  Version16Dot16 . |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getMajorNumber()](#getMajorNumber--) | Hämtar huvud‑\_version‑nummer. |
| [getMinorNumber()](#getMinorNumber--) | Hämtar mindre‑\_version‑nummer. |
| [getRawBytes()](#getRawBytes--) | Hämtar alla råa bitar för Version16Dot16 \_version‑nummer som byte‑array med storlek 4 byte. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setMajorNumber(int value)](#setMajorNumber-int-) | Sätter huvud‑\_version‑nummer. |
| [setMinorNumber(int value)](#setMinorNumber-int-) | Sätter mindre‑\_version‑nummer. |
| [toString()](#toString--) | Returnerar \_version‑värdet som en formaterad sträng. Till exempel \"0.5\", \"1.1\", \"3.0\" osv. |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### Version16Dot16() {#Version16Dot16--}
```
public Version16Dot16()
```


Konstruktor

### Version16Dot16(int majorNumber, int minorNumber) {#Version16Dot16-int-int-}
```
public Version16Dot16(int majorNumber, int minorNumber)
```


Konstruktor

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| majorNumber | int | Huvud‑\_version‑nummer |
| minorNumber | int | Mindre‑\_version‑nummer |

### clone() {#clone--}
```
public Object clone()
```


Skapa en kopia av objektet  Version16Dot16 .

**Returns:**
java.lang.Object - Objekt av typen  Version16Dot16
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
### getMajorNumber() {#getMajorNumber--}
```
public int getMajorNumber()
```


Hämtar huvud \_version‑nummer. Värdet har bara mening i hexadecimal notation, till exempel \_version 0.5 för 'maxp' i faktiska teckensnittsfiler är 4 byte: \{0, 0, 80, 0\}, vilket har hexadecimal representation 0x00005000. Efter att ha läst denna \_version från teckensnittsfilen, kommer huvud‑ och undernummer för objektet  Version16Dot16  att vara 0 respektive 20480. Och dessa värden i hexadecimal form är 0x0000 och 0x5000.

**Returns:**
int - Huvud \_version‑nummer.
### getMinorNumber() {#getMinorNumber--}
```
public int getMinorNumber()
```


Hämtar under \_version‑nummer. Värdet har bara mening i hexadecimal notation, till exempel \_version 0.5 för 'maxp' i faktiska teckensnittsfiler är 4 byte: \{0, 0, 80, 0\}, vilket har hexadecimal representation 0x00005000. Efter att ha läst denna \_version från teckensnittsfilen, kommer huvud‑ och undernummer för objektet  Version16Dot16  att vara 0 respektive 20480. Och dessa värden i hexadecimal form är 0x0000 och 0x5000.

**Returns:**
int - Under \_version‑nummer.
### getRawBytes() {#getRawBytes--}
```
public byte[] getRawBytes()
```


Hämtar alla råa bitar för Version16Dot16 \_version‑nummer som byte‑array med storlek 4 byte.

**Returns:**
byte[] - Alla råa bitar för Version16Dot16 \_version‑nummer som byte‑array med storlek 4 byte.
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




### setMajorNumber(int value) {#setMajorNumber-int-}
```
public void setMajorNumber(int value)
```


Ställer in huvud \_version‑nummer. Värdet har bara mening i hexadecimal notation, till exempel \_version 0.5 för 'maxp' i faktiska teckensnittsfiler är 4 byte: \{0, 0, 80, 0\}, vilket har hexadecimal representation 0x00005000. Efter att ha läst denna \_version från teckensnittsfilen, kommer huvud‑ och undernummer för objektet  Version16Dot16  att vara 0 respektive 20480. Och dessa värden i hexadecimal form är 0x0000 och 0x5000.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int | Huvud \_version‑nummer. |

### setMinorNumber(int value) {#setMinorNumber-int-}
```
public void setMinorNumber(int value)
```


Ställer in under \_version‑nummer. Värdet har bara mening i hexadecimal notation, till exempel \_version 0.5 för 'maxp' i faktiska teckensnittsfiler är 4 byte: \{0, 0, 80, 0\}, vilket har hexadecimal representation 0x00005000. Efter att ha läst denna \_version från teckensnittsfilen, kommer huvud‑ och undernummer för objektet  Version16Dot16  att vara 0 respektive 20480. Och dessa värden i hexadecimal form är 0x0000 och 0x5000.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int | Under \_version‑nummer. |

### toString() {#toString--}
```
public String toString()
```


Returnerar \_version‑värdet som en formaterad sträng. Till exempel \"0.5\", \"1.1\", \"3.0\" osv.

**Returns:**
java.lang.String - Objekt av  String  typ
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

