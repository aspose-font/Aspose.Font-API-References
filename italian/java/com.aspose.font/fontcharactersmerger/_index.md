---
title: "FontCharactersMerger"
second_title: "Riferimento API di Aspose.Font per Java"
description: "Dichiara la funzionalità per unire font di tipi diversi."
type: docs
weight: 36
url: /it/java/com.aspose.font/fontcharactersmerger/
---
**Inheritance:**
java.lang.Object
```
public abstract class FontCharactersMerger
```

Dichiara la funzionalità per unire caratteri tipografici di tipi diversi. È necessario una coppia di caratteri per l'operazione di unione. Un carattere di questa coppia è considerato primario. Ciò significa che molte caratteristiche, relative al carattere tipografico finale unito, come metriche, struttura di codifica e altre, saranno prese da questo carattere primario. L'altro carattere della coppia (secondario) fornisce solo i glifi per il carattere tipografico finale.
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getClass()](#getClass--) |  |
| [getPrimaryFont()](#getPrimaryFont--) | Ottiene il carattere tipografico primario. |
| [getSecondaryFont()](#getSecondaryFont--) | Ottiene il carattere tipografico secondario. |
| [hashCode()](#hashCode--) |  |
| [mergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, String newFontName)](#mergeFonts-com.aspose.font.GlyphId---com.aspose.font.GlyphId---java.lang.String-) | Unisce i caratteri tipografici in base alle liste di glifi fornite. |
| [mergeFonts(int[] primaryFontCharCodes, int[] secondaryFontCharCodes, String newFontName)](#mergeFonts-int---int---java.lang.String-) | Unisce i caratteri tipografici in base alle liste di codici di carattere fornite. |
| [mergeFonts(Map<Integer,GlyphId> primaryFontDict, Map<Integer,GlyphId> secondaryFontDict, String newFontName)](#mergeFonts-java.util.Map-java.lang.Integer-com.aspose.font.GlyphId--java.util.Map-java.lang.Integer-com.aspose.font.GlyphId--java.lang.String-) | Questo metodo \_version è progettato per i casi in cui si desidera impostare esplicitamente i codici di carattere per i glifi nel carattere tipografico risultante. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getPrimaryFont() {#getPrimaryFont--}
```
public abstract Font getPrimaryFont()
```


Ottiene il carattere tipografico primario.

**Returns:**
[Font](../../com.aspose.font/font) - The primary font.
### getSecondaryFont() {#getSecondaryFont--}
```
public abstract Font getSecondaryFont()
```


Ottiene il carattere tipografico secondario.

**Returns:**
[Font](../../com.aspose.font/font) - The secondary font.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### mergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, String newFontName) {#mergeFonts-com.aspose.font.GlyphId---com.aspose.font.GlyphId---java.lang.String-}
```
public abstract Font mergeFonts(GlyphId[] primaryFontGlyphs, GlyphId[] secondaryFontGlyphs, String newFontName)
```


Unisce i caratteri tipografici in base alle liste di glifi fornite. Cerca un codice di carattere per ogni glifo fornito e aggiunge il codice di carattere trovato con il glifo corrispondente nel nuovo carattere tipografico risultante.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| primaryFontGlyphs | [GlyphId\[\]](../../com.aspose.font/glyphid) | Elenco dei glifi da prendere dal carattere tipografico primario. |
| secondaryFontGlyphs | [GlyphId\[\]](../../com.aspose.font/glyphid) | Elenco dei glifi da prendere dal carattere tipografico secondario. |
| newFontName | java.lang.String | Nome desiderato per il carattere tipografico risultante. |

**Returns:**
[Font](../../com.aspose.font/font) - Merged font
### mergeFonts(int[] primaryFontCharCodes, int[] secondaryFontCharCodes, String newFontName) {#mergeFonts-int---int---java.lang.String-}
```
public abstract Font mergeFonts(int[] primaryFontCharCodes, int[] secondaryFontCharCodes, String newFontName)
```


Unisce i caratteri tipografici in base alle liste di codici di carattere fornite. Per creare il carattere tipografico risultante desiderato, basta passare i codici dei simboli dai caratteri originali che si desidera includere nel carattere risultante. I glifi relativi ai codici forniti saranno trovati automaticamente. Ad esempio, se si desidera includere i glifi relativi alle lettere A e B dal primo carattere e i glifi relativi alle lettere C e D dal secondo carattere, basta chiamare questo metodo così: `mergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, \"NewFont\")`

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| primaryFontCharCodes | int[] | Codici da prendere dal font primario. |
| secondaryFontCharCodes | int[] | Codici da prendere dal font secondario. |
| newFontName | java.lang.String | Nome desiderato per il font risultante. |

**Returns:**
[Font](../../com.aspose.font/font) - Merged font.
### mergeFonts(Map<Integer,GlyphId> primaryFontDict, Map<Integer,GlyphId> secondaryFontDict, String newFontName) {#mergeFonts-java.util.Map-java.lang.Integer-com.aspose.font.GlyphId--java.util.Map-java.lang.Integer-com.aspose.font.GlyphId--java.lang.String-}
```
public abstract Font mergeFonts(Map<Integer,GlyphId> primaryFontDict, Map<Integer,GlyphId> secondaryFontDict, String newFontName)
```


Questo metodo \_version è progettato per i casi in cui si desidera impostare esplicitamente i codici dei caratteri per i glifi nel font risultante. Non è obbligatorio che il codice del glifo fornito sia incluso nel font originale. Lo scopo del codice passato è che venga associato all'identificatore del glifo corrispondente nel font risultante. Pertanto, la regola per elaborare ogni coppia passata tramite il parametro dizionario [code, glyph identifier] è che solo l'identificatore del glifo verrà preso dal font originale e poi sarà collegato al codice corrispondente nel font risultante. Questo può essere utile quando alcuni codici del primo font confliggono con gli stessi codici del secondo font.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| primaryFontDict | java.util.Map<java.lang.Integer,com.aspose.font.GlyphId> | Dizionario con coppie [symbol code, glyph identifier] dal font primario. |
| secondaryFontDict | java.util.Map<java.lang.Integer,com.aspose.font.GlyphId> | Dizionario con coppie [symbol code, glyph identifier] dal font secondario. |
| newFontName | java.lang.String | Nome desiderato per il font risultante. |

**Returns:**
[Font](../../com.aspose.font/font) - Merged font.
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

