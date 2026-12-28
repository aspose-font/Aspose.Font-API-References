---
title: "TtfFontAdoptionOptions"
second_title: "Référence API d'Aspose.Font pour Java"
description: "Définit une façon de créer des polices"
type: docs
weight: 103
url: /fr/java/com.aspose.font/ttffontadoptionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontAdoptionOptions](../../com.aspose.font/fontadoptionoptions)
```
public class TtfFontAdoptionOptions extends FontAdoptionOptions
```

Définit une façon de créer des polices
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [TtfFontAdoptionOptions()](#TtfFontAdoptionOptions--) | Crée un nouvel objet d'adoption de police |
| [TtfFontAdoptionOptions(boolean adoptHinting)](#TtfFontAdoptionOptions-boolean-) | Crée un nouvel objet d'adoption de police |
| [TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)](#TtfFontAdoptionOptions-boolean-boolean-) | Crée un nouvel objet d'adoption de police |
## Méthodes

| Méthode | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdoptHinting()](#getAdoptHinting--) | Définit une option pour adopter les structures de hinting communes lors de la création d'une nouvelle police |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [isCopyFontDefinition()](#isCopyFontDefinition--) | Lorsqu'elle est activée, indique que l'objet FontDefinition doit être copié depuis la police source. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAdoptHinting(boolean value)](#setAdoptHinting-boolean-) |  |
| [setCopyFontDefinition(boolean copyFontDefinition)](#setCopyFontDefinition-boolean-) | Lorsqu'elle est activée, indique que l'objet FontDefinition doit être copié depuis la police source. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfFontAdoptionOptions() {#TtfFontAdoptionOptions--}
```
public TtfFontAdoptionOptions()
```


Crée un nouvel objet d'adoption de police

### TtfFontAdoptionOptions(boolean adoptHinting) {#TtfFontAdoptionOptions-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting)
```


Crée un nouvel objet d'adoption de police

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| adoptHinting | boolean | déclare le comportement dans le cas où des structures d'optimisation communes peuvent être adoptées lors de la création d'une nouvelle police, si vrai - les structures d'optimisation communes doivent être adoptées |

### TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition) {#TtfFontAdoptionOptions-boolean-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)
```


Crée un nouvel objet d'adoption de police

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| adoptHinting | boolean | déclare le comportement dans le cas où des structures d'optimisation communes peuvent être adoptées lors de la création d'une nouvelle police, si vrai - les structures d'optimisation communes doivent être adoptées. |
| copyFontDefinition | boolean | Spécifie de copier l'objet FontDefinition de la police d'origine. |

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
### getAdoptHinting() {#getAdoptHinting--}
```
public boolean getAdoptHinting()
```


Définit une option pour adopter les structures de hinting communes lors de la création d'une nouvelle police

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


Lorsqu'il est activé, indique que l'objet FontDefinition doit être copié à partir de la police source. Par défaut, l'objet FontDefinition n'est pas copié lors de la création d'une nouvelle police TrueType à partir de l'original, car la police nouvellement créée n'est pas une copie à 100 % de l'original, ce qui peut entraîner une incohérence logique lorsque les polices ne sont pas identiques, mais que leurs objets FontDefinition le sont. Cependant, dans de nombreux scénarios de création de polices, il est nécessaire de stocker les informations FontDefinition de la police source et ce drapeau fournit cette capacité. En le définissant, vous acceptez le risque de l'incohérence logique possible décrite ci‑dessus. False par défaut.

**Returns:**
booléen - vrai si la copie de la définition de police est activée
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
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | boolean |  |

### setCopyFontDefinition(boolean copyFontDefinition) {#setCopyFontDefinition-boolean-}
```
public void setCopyFontDefinition(boolean copyFontDefinition)
```


Lorsqu'il est activé, indique que l'objet FontDefinition doit être copié à partir de la police source. Par défaut, l'objet FontDefinition n'est pas copié lors de la création d'une nouvelle police TrueType à partir de l'original, car la police nouvellement créée n'est pas une copie à 100 % de l'original, ce qui peut entraîner une incohérence logique lorsque les polices ne sont pas identiques, mais que leurs objets FontDefinition le sont. Cependant, dans de nombreux scénarios de création de polices, il est nécessaire de stocker les informations FontDefinition de la police source et ce drapeau fournit cette capacité. En le définissant, vous acceptez le risque de l'incohérence logique possible décrite ci‑dessus. False par défaut.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| copyFontDefinition | boolean | la valeur à définir |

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

