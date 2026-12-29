---
title: "CffFontMetrics"
second_title: "Référence API d'Aspose.Font pour Java"
description: "Implémentation des métriques de police CFF"
type: docs
weight: 21
url: /fr/java/com.aspose.font/cfffontmetrics/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontMetrics](../../com.aspose.font/fontmetrics)
```
public class CffFontMetrics extends FontMetrics
```

Implémentation des métriques de police CFF
## Méthodes

| Méthode | Description |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAscender()](#getAscender--) | Obtient la valeur Ascender. |
| [getAscender(double fontSize)](#getAscender-double-) | Renvoie l'ascender pour une taille de Font spécifique. |
| [getClass()](#getClass--) |  |
| [getDescender()](#getDescender--) | Obtient la valeur du Descender. |
| [getDescender(double fontSize)](#getDescender-double-) | Renvoie le descender pour une taille de Font spécifique. |
| [getFontBBox()](#getFontBBox--) | Obtient la valeur de FontBBox. |
| [getFontMatrix()](#getFontMatrix--) | Obtient la valeur de FontMatrix. |
| [getFontMatrixForGlyph(GlyphId glyphId)](#getFontMatrixForGlyph-com.aspose.font.GlyphId-) | Calcule la matrice de transformation pour le glyphe spécifié par son identifiant. |
| [getGlyphBBox(GlyphId glyphId)](#getGlyphBBox-com.aspose.font.GlyphId-) | Renvoie le Bbox du glyph. |
| [getGlyphWidth(GlyphId glyphId)](#getGlyphWidth-com.aspose.font.GlyphId-) | Renvoie la largeur du glyph. |
| [getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId)](#getKerningValue-com.aspose.font.GlyphId-com.aspose.font.GlyphId-) | Renvoie la valeur du kerning pour la paire de glyphs. |
| [getLineGap()](#getLineGap--) | Obtient la valeur de LineGap. |
| [getTypoAscender()](#getTypoAscender--) | Obtient la valeur de TypoAscender. |
| [getTypoAscender(double fontSize)](#getTypoAscender-double-) | Renvoie l'ascender typographique pour une taille de Font spécifique. |
| [getTypoDescender()](#getTypoDescender--) | Obtient la valeur de TypoDescender. |
| [getTypoDescender(double fontSize)](#getTypoDescender-double-) | Renvoie le descender typographique pour une taille de police spécifique |
| [getTypoLineGap()](#getTypoLineGap--) | Obtient la valeur de TypoLineGap. |
| [getTypoLineGap(double fontSize)](#getTypoLineGap-double-) | Renvoie le line gap pour une taille de Font spécifique. |
| [getUnitsPerEM()](#getUnitsPerEM--) | Obtient la valeur de UnitsPerEM. |
| [hashCode()](#hashCode--) |  |
| [isFixedPitch()](#isFixedPitch--) | Obtient la valeur de IsFixedPitch. |
| [measureString(String unicode, double fontSize)](#measureString-java.lang.String-double-) | Mesure la chaîne et renvoie la largeur de la chaîne. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAscender(double value)](#setAscender-double-) | Définit la valeur de Ascender. |
| [setDescender(double value)](#setDescender-double-) | Définit la valeur de Descender. |
| [setGlyphWidth(GlyphId glyphId, double value)](#setGlyphWidth-com.aspose.font.GlyphId-double-) |  |
| [setTypoAscender(double value)](#setTypoAscender-double-) | Définit la valeur de TypoAscender. |
| [setTypoDescender(double value)](#setTypoDescender-double-) | Définit la valeur de TypoDescender. |
| [setUnitsPerEM(long value)](#setUnitsPerEM-long-) | Définit la valeur de UnitsPerEM. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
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
### getAscender() {#getAscender--}
```
public double getAscender()
```


Obtient la valeur Ascender.

**Returns:**
double - valeur de Ascender.
### getAscender(double fontSize) {#getAscender-double-}
```
public double getAscender(double fontSize)
```


Renvoie l'ascender pour une taille de Font spécifique.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| fontSize | double | Taille de police. |

**Returns:**
double - valeur de Ascender.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getDescender() {#getDescender--}
```
public double getDescender()
```


Obtient la valeur du Descender.

**Returns:**
double - valeur du descendeur.
### getDescender(double fontSize) {#getDescender-double-}
```
public double getDescender(double fontSize)
```


Renvoie le descender pour une taille de Font spécifique.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| fontSize | double | Taille de police. |

**Returns:**
double - valeur du descendeur.
### getFontBBox() {#getFontBBox--}
```
public FontBBox getFontBBox()
```


Obtient la valeur de FontBBox.

**Returns:**
[FontBBox](../../com.aspose.font/fontbbox) - FontBBox value.
### getFontMatrix() {#getFontMatrix--}
```
public TransformationMatrix getFontMatrix()
```


Obtient la valeur de FontMatrix.

**Returns:**
[TransformationMatrix](../../com.aspose.font/transformationmatrix) - FontMatrix value.
### getFontMatrixForGlyph(GlyphId glyphId) {#getFontMatrixForGlyph-com.aspose.font.GlyphId-}
```
public TransformationMatrix getFontMatrixForGlyph(GlyphId glyphId)
```


Calcule la matrice de transformation pour le glyphe spécifié par son identifiant.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Identifiant du glyphe. |

**Returns:**
[TransformationMatrix](../../com.aspose.font/transformationmatrix) - Glyph transformation matrix.
### getGlyphBBox(GlyphId glyphId) {#getGlyphBBox-com.aspose.font.GlyphId-}
```
public FontBBox getGlyphBBox(GlyphId glyphId)
```


Renvoie le Bbox du glyphe. Renvoie FontBBox si BBox n'était pas défini pour le glyphe. Peut être remplacé par les héritiers d'encodage de police spécifiques.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Identifiant du glyphe. |

**Returns:**
[FontBBox](../../com.aspose.font/fontbbox) - Glyph BBox.
### getGlyphWidth(GlyphId glyphId) {#getGlyphWidth-com.aspose.font.GlyphId-}
```
public double getGlyphWidth(GlyphId glyphId)
```


Renvoie la largeur du glyphe. Peut être remplacée par les héritiers d'encodage Font spécifiques.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) | Identifiant du glyphe. |

**Returns:**
double - largeur du glyphe.
### getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId) {#getKerningValue-com.aspose.font.GlyphId-com.aspose.font.GlyphId-}
```
public double getKerningValue(GlyphId prevGlyphId, GlyphId nextGlyphId)
```


Renvoie la valeur du kerning pour la paire de glyphs.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| prevGlyphId | [GlyphId](../../com.aspose.font/glyphid) | Premier glyphe de la paire. |
| nextGlyphId | [GlyphId](../../com.aspose.font/glyphid) | Taille de police. |

**Returns:**
double - valeur du crénage.
### getLineGap() {#getLineGap--}
```
public double getLineGap()
```


Obtient la valeur de LineGap.

**Returns:**
double - valeur de LineGap.
### getTypoAscender() {#getTypoAscender--}
```
public double getTypoAscender()
```


Obtient la valeur de TypoAscender.

**Returns:**
double - valeur de TypoAscender.
### getTypoAscender(double fontSize) {#getTypoAscender-double-}
```
public double getTypoAscender(double fontSize)
```


Renvoie l'ascender typographique pour une taille de Font spécifique.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| fontSize | double | Taille de police. |

**Returns:**
double - valeur de l'ascendant typographique.
### getTypoDescender() {#getTypoDescender--}
```
public double getTypoDescender()
```


Obtient la valeur de TypoDescender.

**Returns:**
double - valeur de TypoDescender.
### getTypoDescender(double fontSize) {#getTypoDescender-double-}
```
public double getTypoDescender(double fontSize)
```


Renvoie le descender typographique pour une taille de police spécifique

param fontSize Taille de police.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| fontSize | double |  |

**Returns:**
double - valeur du descendant typographique.
### getTypoLineGap() {#getTypoLineGap--}
```
public double getTypoLineGap()
```


Obtient la valeur de TypoLineGap.

**Returns:**
double - valeur de TypoLineGap.
### getTypoLineGap(double fontSize) {#getTypoLineGap-double-}
```
public double getTypoLineGap(double fontSize)
```


Renvoie le line gap pour une taille de Font spécifique.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| fontSize | double | Taille de police. |

**Returns:**
double - valeur de Line gap.
### getUnitsPerEM() {#getUnitsPerEM--}
```
public long getUnitsPerEM()
```


Obtient la valeur de UnitsPerEM.

**Returns:**
long - valeur de UnitsPerEM.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### isFixedPitch() {#isFixedPitch--}
```
public boolean isFixedPitch()
```


Obtient la valeur de IsFixedPitch.

**Returns:**
boolean - valeur de IsFixedPitch.
### measureString(String unicode, double fontSize) {#measureString-java.lang.String-double-}
```
public double measureString(String unicode, double fontSize)
```


Mesure la chaîne et renvoie la largeur de la chaîne.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| unicode | java.lang.String | Chaîne Unicode. |
| fontSize | double | Taille de police. |

**Returns:**
double - largeur de la chaîne.
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




### setAscender(double value) {#setAscender-double-}
```
public void setAscender(double value)
```


Définit la valeur de Ascender.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | double | Valeur de l'ascendant. |

### setDescender(double value) {#setDescender-double-}
```
public void setDescender(double value)
```


Définit la valeur de Descender.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | double | Valeur du descendeur. |

### setGlyphWidth(GlyphId glyphId, double value) {#setGlyphWidth-com.aspose.font.GlyphId-double-}
```
public void setGlyphWidth(GlyphId glyphId, double value)
```


Définit la largeur du glyph.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| glyphId | [GlyphId](../../com.aspose.font/glyphid) |  |
| valeur | double |  |

### setTypoAscender(double value) {#setTypoAscender-double-}
```
public void setTypoAscender(double value)
```


Définit la valeur de TypoAscender.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | double | Valeur de TypoAscender. |

### setTypoDescender(double value) {#setTypoDescender-double-}
```
public void setTypoDescender(double value)
```


Définit la valeur de TypoDescender.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | double | Valeur TypoDescender. |

### setUnitsPerEM(long value) {#setUnitsPerEM-long-}
```
public void setUnitsPerEM(long value)
```


Définit la valeur de UnitsPerEM.

**Parameters:**
| Paramètre | Type | Description |
| --- | --- | --- |
| valeur | long | Valeur UnitsPerEM. |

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

