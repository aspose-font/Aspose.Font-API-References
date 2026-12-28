---
title: "TtfFontAdoptionOptions"
second_title: "Aspose.Font för Java API-referens"
description: "Definierar ett sätt att skapa typsnitt"
type: docs
weight: 103
url: /sv/java/com.aspose.font/ttffontadoptionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontAdoptionOptions](../../com.aspose.font/fontadoptionoptions)
```
public class TtfFontAdoptionOptions extends FontAdoptionOptions
```

Definierar ett sätt att skapa typsnitt
## Konstruktörer

| Konstruktor | Beskrivning |
| --- | --- |
| [TtfFontAdoptionOptions()](#TtfFontAdoptionOptions--) | Skapar ett nytt teckensnittsadoptionsobjekt |
| [TtfFontAdoptionOptions(boolean adoptHinting)](#TtfFontAdoptionOptions-boolean-) | Skapar ett nytt teckensnittsadoptionsobjekt |
| [TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)](#TtfFontAdoptionOptions-boolean-boolean-) | Skapar ett nytt teckensnittsadoptionsobjekt |
## Metoder

| Metod | Beskrivning |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdoptHinting()](#getAdoptHinting--) | Ställer in ett alternativ för att anta vanliga hintningsstrukturer under skapandet av ett nytt teckensnitt |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [isCopyFontDefinition()](#isCopyFontDefinition--) | När aktiverat, specificerar att FontDefinition‑objektet ska kopieras från källteckensnittet. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAdoptHinting(boolean value)](#setAdoptHinting-boolean-) |  |
| [setCopyFontDefinition(boolean copyFontDefinition)](#setCopyFontDefinition-boolean-) | När aktiverat, specificerar att FontDefinition‑objektet ska kopieras från källteckensnittet. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfFontAdoptionOptions() {#TtfFontAdoptionOptions--}
```
public TtfFontAdoptionOptions()
```


Skapar ett nytt teckensnittsadoptionsobjekt

### TtfFontAdoptionOptions(boolean adoptHinting) {#TtfFontAdoptionOptions-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting)
```


Skapar ett nytt teckensnittsadoptionsobjekt

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| adoptHinting | boolean | deklarerar beteende för fallet när vanliga hintningsstrukturer kan antas under skapande av ett nytt teckensnitt, om true - vanliga hintningsstrukturer måste antas |

### TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition) {#TtfFontAdoptionOptions-boolean-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)
```


Skapar ett nytt teckensnittsadoptionsobjekt

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| adoptHinting | boolean | deklarerar beteende för fallet när vanliga hintningsstrukturer kan antas under skapande av ett nytt teckensnitt, om true - vanliga hintningsstrukturer måste antas. |
| copyFontDefinition | boolean | Anger att kopiera FontDefinition-objektet från originalteckensnittet. |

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
### getAdoptHinting() {#getAdoptHinting--}
```
public boolean getAdoptHinting()
```


Ställer in ett alternativ för att anta vanliga hintningsstrukturer under skapandet av ett nytt teckensnitt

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


När den är aktiverad anger den att FontDefinition-objektet ska kopieras från källteckensnittet. Som standard kopieras inte FontDefinition-objektet när ett nytt TrueType-teckensnitt skapas från originalet, eftersom det nysskapade teckensnittet inte är en 100 % kopia av originalet, vilket kan leda till en logisk inkonsekvens när teckensnitten inte är identiska men deras FontDefinition-objekt är det. I många scenarier för teckensnittsskapande är det dock nödvändigt att lagra FontDefinition-information från källteckensnittet och detta flagg ger den möjligheten. Genom att sätta den accepterar du risken för den möjliga logiska inkonsekvens som beskrivits ovan. False som standard.

**Returns:**
boolean - true om kopiering av fontdefinition är aktiverad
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
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| värde | boolean |  |

### setCopyFontDefinition(boolean copyFontDefinition) {#setCopyFontDefinition-boolean-}
```
public void setCopyFontDefinition(boolean copyFontDefinition)
```


När den är aktiverad anger den att FontDefinition-objektet ska kopieras från källteckensnittet. Som standard kopieras inte FontDefinition-objektet när ett nytt TrueType-teckensnitt skapas från originalet, eftersom det nysskapade teckensnittet inte är en 100 % kopia av originalet, vilket kan leda till en logisk inkonsekvens när teckensnitten inte är identiska men deras FontDefinition-objekt är det. I många scenarier för teckensnittsskapande är det dock nödvändigt att lagra FontDefinition-information från källteckensnittet och detta flagg ger den möjligheten. Genom att sätta den accepterar du risken för den möjliga logiska inkonsekvens som beskrivits ovan. False som standard.

**Parameters:**
| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| copyFontDefinition | boolean | värdet att sätta |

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

