---
title: "FontFileDefinition"
second_title: "Référence API d'Aspose.Font pour Java"
description: "Représente la définition d'un fichier de police."
type: docs
weight: 44
url: /fr/java/com.aspose.font/fontfiledefinition/
---
**Inheritance:**
java.lang.Object
```
public class FontFileDefinition
```

Représente la définition d'un fichier de police.
## Constructeurs

| Constructeur | Description |
| --- | --- |
| [FontFileDefinition(StreamSource streamSource)](#FontFileDefinition-com.aspose.font.StreamSource-) | Crée une définition de fichier en utilisant uniquement le contenu du fichier. |
| [FontFileDefinition(String fileExtension, StreamSource streamSource)](#FontFileDefinition-java.lang.String-com.aspose.font.StreamSource-) | Crée une définition de fichier en utilisant uniquement le contenu du fichier. |
| [FontFileDefinition(String fileExtension, StreamSource streamSource, long offset)](#FontFileDefinition-java.lang.String-com.aspose.font.StreamSource-long-) | Crée une définition de fichier en utilisant uniquement le contenu du fichier. |
| [FontFileDefinition(File fontFile)](#FontFileDefinition-java.io.File-) | Crée une définition de fichier en utilisant le fichier de police (représenté par File) et le contenu du fichier. |
## Méthodes

| Méthode | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getFileExtension()](#getFileExtension--) | Obtient l'extension du fichier. |
| [getFileName()](#getFileName--) | Obtient le nom du fichier. |
| [getOffset()](#getOffset--) | Obtient le décalage à l'intérieur du flux. |
| [getStreamSource()](#getStreamSource--) | Obtient la source du flux. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### FontFileDefinition(StreamSource streamSource) {#FontFileDefinition-com.aspose.font.StreamSource-}
```
public FontFileDefinition(StreamSource streamSource)
```


Crée une définition de fichier en utilisant uniquement le contenu du fichier.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| streamSource | [StreamSource](../../com.aspose.font/streamsource) | Source du flux de police. |

### FontFileDefinition(String fileExtension, StreamSource streamSource) {#FontFileDefinition-java.lang.String-com.aspose.font.StreamSource-}
```
public FontFileDefinition(String fileExtension, StreamSource streamSource)
```


Crée une définition de fichier en utilisant uniquement le contenu du fichier.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| fileExtension | java.lang.String | Extension de fichier de police. |
| streamSource | [StreamSource](../../com.aspose.font/streamsource) | Source du flux de police. |

### FontFileDefinition(String fileExtension, StreamSource streamSource, long offset) {#FontFileDefinition-java.lang.String-com.aspose.font.StreamSource-long-}
```
public FontFileDefinition(String fileExtension, StreamSource streamSource, long offset)
```


Crée une définition de fichier en utilisant uniquement le contenu du fichier.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| fileExtension | java.lang.String | Extension de fichier de police. |
| streamSource | [StreamSource](../../com.aspose.font/streamsource) | Source du flux de police. |
| offset | long | Décalage vers les données de police dans la source du flux. |

### FontFileDefinition(File fontFile) {#FontFileDefinition-java.io.File-}
```
public FontFileDefinition(File fontFile)
```


Crée une définition de fichier en utilisant le fichier de police (représenté par File) et le contenu du fichier.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| fontFile | java.io.File | Objet File. |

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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getFileExtension() {#getFileExtension--}
```
public String getFileExtension()
```


Obtient l'extension du fichier.

**Returns:**
java.lang.String - Extension de fichier.
### getFileName() {#getFileName--}
```
public String getFileName()
```


Obtient le nom du fichier.

**Returns:**
java.lang.String - Nom de fichier.
### getOffset() {#getOffset--}
```
public long getOffset()
```


Obtient le décalage à l'intérieur du flux.

**Returns:**
long - Décalage à l'intérieur du flux.
### getStreamSource() {#getStreamSource--}
```
public StreamSource getStreamSource()
```


Obtient la source du flux.

**Returns:**
[StreamSource](../../com.aspose.font/streamsource) - The stream source.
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

