---
title: "TtfToCffConversionOptions"
second_title: "Référence API d'Aspose.Font pour Java"
description: "Représente les options de conversion d'une police TrueType au format CFF."
type: docs
weight: 121
url: /fr/java/com.aspose.font/ttftocffconversionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.ConversionOptions](../../com.aspose.font/conversionoptions)
```
public class TtfToCffConversionOptions extends ConversionOptions
```

Représente les options de conversion d'une police TrueType au format CFF.
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [TtfToCffConversionOptions()](#TtfToCffConversionOptions--) |  |
## Méthodes

| Méthode | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCffFontName()](#getCffFontName--) | Renvoie le nom de la police CFF créée lors de la conversion d'une police TrueType en CFF. |
| [getClass()](#getClass--) |  |
| [getGenerateCIDKeyedFont()](#getGenerateCIDKeyedFont--) | Indique s'il faut générer une police CFF à clés CID lors de la conversion d'une police TrueType en CFF. |
| [getOrdering()](#getOrdering--) | Renvoie le composant Ordering de l'opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clés CID générée. |
| [getRegistry()](#getRegistry--) | Renvoie le composant Registry de l'opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clés CID générée. |
| [getSupplement()](#getSupplement--) | Renvoie le composant Supplement de l'opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clés CID générée. |
| [getUpdateStringsStrategy()](#getUpdateStringsStrategy--) | Renvoie la stratégie utilisée pour mettre à jour les chaînes dans la structure CFF String INDEX lors de la conversion d'une police du format TTF vers CFF. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCffFontName(String value)](#setCffFontName-java.lang.String-) | Spécifie le nom de la police CFF créée lors de la conversion d'une police TrueType en CFF. |
| [setGenerateCIDKeyedFont(boolean value)](#setGenerateCIDKeyedFont-boolean-) | Spécifie s'il faut générer une police CFF à clés CID lors de la conversion d'une police TrueType en CFF. |
| [setOrdering(String value)](#setOrdering-java.lang.String-) | Spécifie le composant Ordering de l'opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clés CID générée. |
| [setRegistry(String value)](#setRegistry-java.lang.String-) | Spécifie le composant Registry de l'opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clés CID générée. |
| [setSupplement(int value)](#setSupplement-int-) | Spécifie le composant Supplement de l'opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clés CID générée. |
| [setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)](#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-) | Spécifie la stratégie utilisée pour mettre à jour les chaînes dans la structure CFF String INDEX lors de la conversion d'une police du format TTF vers CFF. |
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
| Paramètre | Type | Description |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getCffFontName() {#getCffFontName--}
```
public String getCffFontName()
```


Renvoie le nom de la police CFF créée lors de la conversion d'une police TrueType en CFF. Si vide, le nom de la police TrueType originale est utilisé.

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


Indique s'il faut générer une police CFF à clés CID lors de la conversion d'une police TrueType en CFF. Si  true , une police CFF à clés CID est générée, permettant de conserver jusqu'à 65,535 glyphes de la police TrueType originale, mais sans informations d'encodage. Si  false , une police CFF standard est générée, permettant de conserver les informations d'encodage, mais limitant le nombre de glyphes encodés à 255. La valeur par défaut est true.

**Returns:**
boolean
### getOrdering() {#getOrdering--}
```
public String getOrdering()
```


Renvoie le composant Ordering de l'opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clés CID générée. Cette valeur n'est utilisée que lorsque \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() est  true . La valeur par défaut est "Identity".

**Returns:**
java.lang.String
### getRegistry() {#getRegistry--}
```
public String getRegistry()
```


Renvoie le composant Registry de l'opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clés CID générée. Cette valeur n'est utilisée que lorsque \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() est  true . La valeur par défaut est "Adobe".

**Returns:**
java.lang.String
### getSupplement() {#getSupplement--}
```
public int getSupplement()
```


Renvoie le composant Supplement de l'opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clés CID générée. Cette valeur n'est utilisée que lorsque \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() est  true . La valeur par défaut est 0.

**Returns:**
int
### getUpdateStringsStrategy() {#getUpdateStringsStrategy--}
```
public CffUpdateStringIndexStrategy getUpdateStringsStrategy()
```


Renvoie la stratégie utilisée pour mettre à jour les chaînes dans la structure CFF String INDEX lors de la conversion d'une police du format TTF vers CFF. L'option [CffUpdateStringIndexStrategy.SearchForDuplicates](../../com.aspose.font/cffupdatestringindexstrategy\#SearchForDuplicates) est utilisée par défaut.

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


Spécifie le nom de la police CFF créée lors de la conversion d'une police TrueType en CFF. Si vide, le nom de la police TrueType originale est utilisé.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.String |  |

### setGenerateCIDKeyedFont(boolean value) {#setGenerateCIDKeyedFont-boolean-}
```
public void setGenerateCIDKeyedFont(boolean value)
```


Spécifie s'il faut générer une police CFF à clés CID lors de la conversion d'une police TrueType en CFF. Si  true , une police CFF à clés CID est générée, permettant de conserver jusqu'à 65,535 glyphes de la police TrueType originale, mais sans informations d'encodage. Si  false , une police CFF standard est générée, permettant de conserver les informations d'encodage, mais limitant le nombre de glyphes encodés à 255. La valeur par défaut est true.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | boolean |  |

### setOrdering(String value) {#setOrdering-java.lang.String-}
```
public void setOrdering(String value)
```


Spécifie le composant Ordering de l'opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clés CID générée. Cette valeur n'est utilisée que lorsque \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() est  true . La valeur par défaut est "Identity".

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.String |  |

### setRegistry(String value) {#setRegistry-java.lang.String-}
```
public void setRegistry(String value)
```


Spécifie le composant Registry de l'opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à clés CID générée. Cette valeur n'est utilisée que lorsque \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() est  true . La valeur par défaut est "Adobe"

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | java.lang.String |  |

### setSupplement(int value) {#setSupplement-int-}
```
public void setSupplement(int value)
```


Spécifie le composant Supplement de l'opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à index CID générée. Cette valeur n'est utilisée que lorsque \\#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() est vrai. La valeur par défaut est 0.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | int |  |

### setUpdateStringsStrategy(CffUpdateStringIndexStrategy value) {#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-}
```
public void setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)
```


Spécifie la stratégie utilisée pour mettre à jour les chaînes dans la structure CFF String INDEX lors de la conversion d'une police du format TTF vers CFF.

**Parameters:**
| Paramètre | Type | Description |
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
| Paramètre | Type | Description |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

