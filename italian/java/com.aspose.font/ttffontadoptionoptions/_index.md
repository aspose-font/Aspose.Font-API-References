---
title: "TtfFontAdoptionOptions"
second_title: "Riferimento API di Aspose.Font per Java"
description: "Definisce un modo per creare i font"
type: docs
weight: 103
url: /it/java/com.aspose.font/ttffontadoptionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontAdoptionOptions](../../com.aspose.font/fontadoptionoptions)
```
public class TtfFontAdoptionOptions extends FontAdoptionOptions
```

Definisce un modo per creare i font
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [TtfFontAdoptionOptions()](#TtfFontAdoptionOptions--) | Crea un nuovo oggetto di adozione del font |
| [TtfFontAdoptionOptions(boolean adoptHinting)](#TtfFontAdoptionOptions-boolean-) | Crea un nuovo oggetto di adozione del font |
| [TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)](#TtfFontAdoptionOptions-boolean-boolean-) | Crea un nuovo oggetto di adozione del font |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdoptHinting()](#getAdoptHinting--) | Imposta un'opzione per adottare le strutture di hinting comuni durante la creazione di un nuovo font |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [isCopyFontDefinition()](#isCopyFontDefinition--) | Quando abilitato, specifica che l'oggetto FontDefinition deve essere copiato dal font di origine. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAdoptHinting(boolean value)](#setAdoptHinting-boolean-) |  |
| [setCopyFontDefinition(boolean copyFontDefinition)](#setCopyFontDefinition-boolean-) | Quando abilitato, specifica che l'oggetto FontDefinition deve essere copiato dal font di origine. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfFontAdoptionOptions() {#TtfFontAdoptionOptions--}
```
public TtfFontAdoptionOptions()
```


Crea un nuovo oggetto di adozione del font

### TtfFontAdoptionOptions(boolean adoptHinting) {#TtfFontAdoptionOptions-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting)
```


Crea un nuovo oggetto di adozione del font

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| adoptHinting | boolean | dichiara il comportamento nel caso in cui le strutture di hinting comuni possano essere adottate durante la creazione di un nuovo font; se vero, le strutture di hinting comuni devono essere adottate |

### TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition) {#TtfFontAdoptionOptions-boolean-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)
```


Crea un nuovo oggetto di adozione del font

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| adoptHinting | boolean | dichiara il comportamento nel caso in cui le strutture di hinting comuni possano essere adottate durante la creazione di un nuovo font; se vero, le strutture di hinting comuni devono essere adottate. |
| copyFontDefinition | boolean | Specifica di copiare l'oggetto FontDefinition dal font originale. |

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getAdoptHinting() {#getAdoptHinting--}
```
public boolean getAdoptHinting()
```


Imposta un'opzione per adottare le strutture di hinting comuni durante la creazione di un nuovo font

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


Quando abilitato, specifica che l'oggetto FontDefinition deve essere copiato dal font di origine. Per impostazione predefinita, l'oggetto FontDefinition non viene copiato durante la creazione di un nuovo font TrueType dall'originale, poiché il font appena creato non è una copia al 100% di quello originale, il che può provocare un'incoerenza logica quando i font non sono identici, ma i loro oggetti FontDefinition lo sono. Tuttavia, in molti scenari di creazione di font è necessario conservare le informazioni FontDefinition dal font di origine e questa opzione fornisce tale capacità. Impostandola, si accetta il rischio della possibile incoerenza logica descritta sopra. Falso per impostazione predefinita.

**Returns:**
boolean - vero se la copia della definizione del font è abilitata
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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

### setCopyFontDefinition(boolean copyFontDefinition) {#setCopyFontDefinition-boolean-}
```
public void setCopyFontDefinition(boolean copyFontDefinition)
```


Quando abilitato, specifica che l'oggetto FontDefinition deve essere copiato dal font di origine. Per impostazione predefinita, l'oggetto FontDefinition non viene copiato durante la creazione di un nuovo font TrueType dall'originale, poiché il font appena creato non è una copia al 100% di quello originale, il che può provocare un'incoerenza logica quando i font non sono identici, ma i loro oggetti FontDefinition lo sono. Tuttavia, in molti scenari di creazione di font è necessario conservare le informazioni FontDefinition dal font di origine e questa opzione fornisce tale capacità. Impostandola, si accetta il rischio della possibile incoerenza logica descritta sopra. Falso per impostazione predefinita.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| copyFontDefinition | boolean | il valore da impostare |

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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

