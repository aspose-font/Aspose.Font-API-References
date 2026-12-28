---
title: "TtfToCffConversionOptions"
second_title: "Aspose.Font för Java API-referens"
description: "Representerar alternativ för att konvertera ett TrueType-typsnitt till CFF-format."
type: docs
weight: 121
url: /sv/java/com.aspose.font/ttftocffconversionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.ConversionOptions](../../com.aspose.font/conversionoptions)
```
public class TtfToCffConversionOptions extends ConversionOptions
```

Representerar alternativ för att konvertera ett TrueType-typsnitt till CFF-format.
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [TtfToCffConversionOptions()](#TtfToCffConversionOptions--) |  |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCffFontName()](#getCffFontName--) | Returnerar namnet på CFF-typsnittet som skapas när ett TrueType-typsnitt konverteras till CFF. |
| [getClass()](#getClass--) |  |
| [getGenerateCIDKeyedFont()](#getGenerateCIDKeyedFont--) | Visar om ett CID-nycklat CFF-typsnitt ska genereras när ett TrueType-typsnitt konverteras till CFF. |
| [getOrdering()](#getOrdering--) | Returnerar Ordering-komponenten i ROS (Registry, Ordering, Supplement)-operatorn för det genererade CID-nycklade CFF-typsnittet. |
| [getRegistry()](#getRegistry--) | Returnerar Registry-komponenten i ROS (Registry, Ordering, Supplement)-operatorn för det genererade CID-nycklade CFF-typsnittet. |
| [getSupplement()](#getSupplement--) | Returnerar Supplement-komponenten i ROS (Registry, Ordering, Supplement)-operatorn för det genererade CID-nycklade CFF-typsnittet. |
| [getUpdateStringsStrategy()](#getUpdateStringsStrategy--) | Returnerar strategin som används för att uppdatera strängar i CFF String INDEX-strukturen när typsnitt konverteras från TTF till CFF-format. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCffFontName(String value)](#setCffFontName-java.lang.String-) | Anger namnet på CFF-typsnittet som skapas när ett TrueType-typsnitt konverteras till CFF. |
| [setGenerateCIDKeyedFont(boolean value)](#setGenerateCIDKeyedFont-boolean-) | Anger om ett CID-nycklat CFF-typsnitt ska genereras när ett TrueType-typsnitt konverteras till CFF. |
| [setOrdering(String value)](#setOrdering-java.lang.String-) | Anger Ordering-komponenten i ROS (Registry, Ordering, Supplement)-operatorn för det genererade CID-nycklade CFF-typsnittet. |
| [setRegistry(String value)](#setRegistry-java.lang.String-) | Anger Registry-komponenten i ROS (Registry, Ordering, Supplement)-operatorn för det genererade CID-nycklade CFF-teckensnittet. |
| [setSupplement(int value)](#setSupplement-int-) | Anger Supplement-komponenten i ROS (Registry, Ordering, Supplement)-operatorn för det genererade CID-nycklade CFF-teckensnittet. |
| [setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)](#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-) | Anger strategi som används för att uppdatera strängar i CFF String INDEX-strukturen när teckensnitt konverteras från TTF till CFF-format. |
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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getCffFontName() {#getCffFontName--}
```
public String getCffFontName()
```


Returnerar namnet på CFF-teckensnittet som skapas när ett TrueType-teckensnitt konverteras till CFF. Om det är tomt används namnet på det ursprungliga TrueType-teckensnittet.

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


Visar om en CID-nycklad CFF-teckensnitt ska genereras när ett TrueType-teckensnitt konverteras till CFF. Om  true  genereras ett CID-nycklat CFF-teckensnitt, vilket möjliggör att upp till 65,535 glyfer från det ursprungliga TrueType-teckensnittet bevaras, men utan kodningsinformation. Om  false  genereras ett vanligt CFF-teckensnitt, vilket möjliggör att kodningsinformation bevaras, men begränsar antalet kodade glyfer till 255. Standardvärdet är true.

**Returns:**
boolean
### getOrdering() {#getOrdering--}
```
public String getOrdering()
```


Returnerar Ordering-komponenten i ROS (Registry, Ordering, Supplement)-operatorn för det genererade CID-nycklade CFF-teckensnittet. Detta värde används endast när \\#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() är  true . Standardvärdet är "Identity".

**Returns:**
java.lang.String
### getRegistry() {#getRegistry--}
```
public String getRegistry()
```


Returnerar Registry-komponenten i ROS (Registry, Ordering, Supplement)-operatorn för det genererade CID-nycklade CFF-teckensnittet. Detta värde används endast när \\#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() är  true . Standardvärdet är "Adobe".

**Returns:**
java.lang.String
### getSupplement() {#getSupplement--}
```
public int getSupplement()
```


Returnerar Supplement-komponenten i ROS (Registry, Ordering, Supplement)-operatorn för det genererade CID-nycklade CFF-teckensnittet. Detta värde används endast när \\#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() är  true . Standardvärdet är 0.

**Returns:**
int
### getUpdateStringsStrategy() {#getUpdateStringsStrategy--}
```
public CffUpdateStringIndexStrategy getUpdateStringsStrategy()
```


Returnerar strategi som används för att uppdatera strängar i CFF String INDEX-strukturen när teckensnitt konverteras från TTF till CFF-format. Alternativet [CffUpdateStringIndexStrategy.SearchForDuplicates](../../com.aspose.font/cffupdatestringindexstrategy\\#SearchForDuplicates) används som standard.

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


Anger namnet på CFF-teckensnittet som skapas när ett TrueType-teckensnitt konverteras till CFF. Om det är tomt används namnet på det ursprungliga TrueType-teckensnittet.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### setGenerateCIDKeyedFont(boolean value) {#setGenerateCIDKeyedFont-boolean-}
```
public void setGenerateCIDKeyedFont(boolean value)
```


Anger om ett CID-nycklat CFF-teckensnitt ska genereras när ett TrueType-teckensnitt konverteras till CFF. Om  true  genereras ett CID-nycklat CFF-teckensnitt, vilket möjliggör att upp till 65,535 glyfer från det ursprungliga TrueType-teckensnittet bevaras, men utan kodningsinformation. Om  false  genereras ett vanligt CFF-teckensnitt, vilket möjliggör att kodningsinformation bevaras, men begränsar antalet kodade glyfer till 255. Standardvärdet är true.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | boolean |  |

### setOrdering(String value) {#setOrdering-java.lang.String-}
```
public void setOrdering(String value)
```


Anger Ordering-komponenten i ROS (Registry, Ordering, Supplement)-operatorn för det genererade CID-nycklade CFF-teckensnittet. Detta värde används endast när \\#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() är  true . Standardvärdet är "Identity".

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### setRegistry(String value) {#setRegistry-java.lang.String-}
```
public void setRegistry(String value)
```


Anger Registry-komponenten i ROS (Registry, Ordering, Supplement)-operatorn för det genererade CID-nycklade CFF-teckensnittet. Detta värde används endast när \\#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() är  true . Standardvärdet är "Adobe".

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | java.lang.String |  |

### setSupplement(int value) {#setSupplement-int-}
```
public void setSupplement(int value)
```


Anger supplementkomponenten i ROS (Registry, Ordering, Supplement)-operatorn för den genererade CID‑nycklade CFF‑fonten. Detta värde används endast när \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() är true. Standardvärdet är 0.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | int |  |

### setUpdateStringsStrategy(CffUpdateStringIndexStrategy value) {#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-}
```
public void setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)
```


Anger strategi som används för att uppdatera strängar i CFF String INDEX-strukturen när teckensnitt konverteras från TTF till CFF-format.

**Parameters:**
| Parameter | Typ | Beskrivning |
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

