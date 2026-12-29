---
title: "TtfToCffConversionOptions"
second_title: "Riferimento API di Aspose.Font per Java"
description: "Rappresenta le opzioni per convertire un font TrueType in formato CFF."
type: docs
weight: 121
url: /it/java/com.aspose.font/ttftocffconversionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.ConversionOptions](../../com.aspose.font/conversionoptions)
```
public class TtfToCffConversionOptions extends ConversionOptions
```

Rappresenta le opzioni per convertire un font TrueType in formato CFF.
## Costruttori

| Costruttore | Descrizione |
| --- | --- |
| [TtfToCffConversionOptions()](#TtfToCffConversionOptions--) |  |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCffFontName()](#getCffFontName--) | Restituisce il nome del font CFF creato durante la conversione di un font TrueType in CFF. |
| [getClass()](#getClass--) |  |
| [getGenerateCIDKeyedFont()](#getGenerateCIDKeyedFont--) | Indica se generare un font CFF con chiave CID durante la conversione di un font TrueType in CFF. |
| [getOrdering()](#getOrdering--) | Restituisce il componente Ordering dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. |
| [getRegistry()](#getRegistry--) | Restituisce il componente Registry dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. |
| [getSupplement()](#getSupplement--) | Restituisce il componente Supplement dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. |
| [getUpdateStringsStrategy()](#getUpdateStringsStrategy--) | Restituisce la strategia utilizzata per aggiornare le stringhe nella struttura CFF String INDEX durante la conversione del font da formato TTF a CFF. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCffFontName(String value)](#setCffFontName-java.lang.String-) | Specifica il nome del font CFF creato durante la conversione di un font TrueType in CFF. |
| [setGenerateCIDKeyedFont(boolean value)](#setGenerateCIDKeyedFont-boolean-) | Specifica se generare un font CFF con chiave CID durante la conversione di un font TrueType in CFF. |
| [setOrdering(String value)](#setOrdering-java.lang.String-) | Specifica il componente Ordering dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF con chiave CID generato. |
| [setRegistry(String value)](#setRegistry-java.lang.String-) | Specifica il componente Registry dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF a chiave CID generato. |
| [setSupplement(int value)](#setSupplement-int-) | Specifica il componente Supplement dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF a chiave CID generato. |
| [setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)](#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-) | Specifica la strategia utilizzata per aggiornare le stringhe nella struttura CFF String INDEX durante la conversione del font da TTF a formato CFF. |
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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getCffFontName() {#getCffFontName--}
```
public String getCffFontName()
```


Restituisce il nome del font CFF creato durante la conversione di un font TrueType in CFF. Se vuoto, viene utilizzato il nome del font TrueType originale.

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


Indica se generare un font CFF a chiave CID durante la conversione di un font TrueType in CFF. Se  true , viene generato un font CFF a chiave CID, consentendo di preservare fino a 65.535 glifi dal font TrueType originale, ma senza informazioni di codifica. Se  false , viene generato un font CFF normale, consentendo di preservare le informazioni di codifica, ma limitando il numero di glifi codificati a 255. Il valore predefinito è true.

**Returns:**
boolean
### getOrdering() {#getOrdering--}
```
public String getOrdering()
```


Restituisce il componente Ordering dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF a chiave CID generato. Questo valore è usato solo quando \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() è  true . Il valore predefinito è \"Identity\".

**Returns:**
java.lang.String
### getRegistry() {#getRegistry--}
```
public String getRegistry()
```


Restituisce il componente Registry dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF a chiave CID generato. Questo valore è usato solo quando \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() è  true . Il valore predefinito è \"Adobe\".

**Returns:**
java.lang.String
### getSupplement() {#getSupplement--}
```
public int getSupplement()
```


Restituisce il componente Supplement dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF a chiave CID generato. Questo valore è usato solo quando \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() è  true . Il valore predefinito è 0.

**Returns:**
int
### getUpdateStringsStrategy() {#getUpdateStringsStrategy--}
```
public CffUpdateStringIndexStrategy getUpdateStringsStrategy()
```


Restituisce la strategia utilizzata per aggiornare le stringhe nella struttura CFF String INDEX durante la conversione del font da TTF a formato CFF. L'opzione [CffUpdateStringIndexStrategy.SearchForDuplicates](../../com.aspose.font/cffupdatestringindexstrategy\#SearchForDuplicates) è usata per impostazione predefinita.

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


Specifica il nome del font CFF creato durante la conversione di un font TrueType in CFF. Se vuoto, viene utilizzato il nome del font TrueType originale.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setGenerateCIDKeyedFont(boolean value) {#setGenerateCIDKeyedFont-boolean-}
```
public void setGenerateCIDKeyedFont(boolean value)
```


Specifica se generare un font CFF a chiave CID durante la conversione di un font TrueType in CFF. Se  true , viene generato un font CFF a chiave CID, consentendo di preservare fino a 65.535 glifi dal font TrueType originale, ma senza informazioni di codifica. Se  false , viene generato un font CFF normale, consentendo di preservare le informazioni di codifica, ma limitando il numero di glifi codificati a 255. Il valore predefinito è true.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | boolean |  |

### setOrdering(String value) {#setOrdering-java.lang.String-}
```
public void setOrdering(String value)
```


Specifica il componente Ordering dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF a chiave CID generato. Questo valore è usato solo quando \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() è  true . Il valore predefinito è \"Identity\".

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setRegistry(String value) {#setRegistry-java.lang.String-}
```
public void setRegistry(String value)
```


Specifica il componente Registry dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF a chiave CID generato. Questo valore è usato solo quando \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() è  true . Il valore predefinito è \"Adobe\".

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | java.lang.String |  |

### setSupplement(int value) {#setSupplement-int-}
```
public void setSupplement(int value)
```


Specifica il componente Supplement dell'operatore ROS (Registry, Ordering, Supplement) per il font CFF a chiave CID generato. Questo valore è usato solo quando \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() è  true . Il valore predefinito è 0.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | int |  |

### setUpdateStringsStrategy(CffUpdateStringIndexStrategy value) {#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-}
```
public void setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)
```


Specifica la strategia utilizzata per aggiornare le stringhe nella struttura CFF String INDEX durante la conversione del font da TTF a formato CFF.

**Parameters:**
| Parametro | Tipo | Descrizione |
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

