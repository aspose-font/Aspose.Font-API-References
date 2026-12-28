---
title: "TtfToCffConversionOptions"
second_title: "Справочник API Aspose.Font для Java"
description: "Представляет параметры конвертации TrueType‑шрифта в формат CFF."
type: docs
weight: 121
url: /ru/java/com.aspose.font/ttftocffconversionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.ConversionOptions](../../com.aspose.font/conversionoptions)
```
public class TtfToCffConversionOptions extends ConversionOptions
```

Представляет параметры конвертации TrueType‑шрифта в формат CFF.
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [TtfToCffConversionOptions()](#TtfToCffConversionOptions--) |  |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getCffFontName()](#getCffFontName--) | Возвращает имя шрифта CFF, созданного при конвертации шрифта TrueType в CFF. |
| [getClass()](#getClass--) |  |
| [getGenerateCIDKeyedFont()](#getGenerateCIDKeyedFont--) | Указывает, следует ли генерировать CFF‑шрифт с CID‑ключом при конвертации шрифта TrueType в CFF. |
| [getOrdering()](#getOrdering--) | Возвращает компонент Ordering оператора ROS (Registry, Ordering, Supplement) для сгенерированного CFF‑шрифта с CID‑ключом. |
| [getRegistry()](#getRegistry--) | Возвращает компонент Registry оператора ROS (Registry, Ordering, Supplement) для сгенерированного CFF‑шрифта с CID‑ключом. |
| [getSupplement()](#getSupplement--) | Возвращает компонент Supplement оператора ROS (Registry, Ordering, Supplement) для сгенерированного CFF‑шрифта с CID‑ключом. |
| [getUpdateStringsStrategy()](#getUpdateStringsStrategy--) | Возвращает стратегию, используемую для обновления строк в структуре CFF String INDEX при конвертации шрифта из формата TTF в CFF. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setCffFontName(String value)](#setCffFontName-java.lang.String-) | Указывает имя CFF‑шрифта, созданного при конвертации шрифта TrueType в CFF. |
| [setGenerateCIDKeyedFont(boolean value)](#setGenerateCIDKeyedFont-boolean-) | Указывает, следует ли генерировать CFF‑шрифт с CID‑ключом при конвертации шрифта TrueType в CFF. |
| [setOrdering(String value)](#setOrdering-java.lang.String-) | Указывает компонент Ordering оператора ROS (Registry, Ordering, Supplement) для сгенерированного CFF‑шрифта с CID‑ключом. |
| [setRegistry(String value)](#setRegistry-java.lang.String-) | Указывает компонент Registry оператора ROS (Registry, Ordering, Supplement) для сгенерированного CID‑ключевого шрифта CFF. |
| [setSupplement(int value)](#setSupplement-int-) | Указывает компонент Supplement оператора ROS (Registry, Ordering, Supplement) для сгенерированного CID‑ключевого шрифта CFF. |
| [setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)](#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-) | Указывает стратегию, используемую для обновления строк в структуре CFF String INDEX при преобразовании шрифта из формата TTF в CFF. |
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
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### getCffFontName() {#getCffFontName--}
```
public String getCffFontName()
```


Возвращает имя шрифта CFF, созданного при преобразовании шрифта TrueType в CFF. Если пусто, используется имя исходного шрифта TrueType.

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


Показывает, следует ли генерировать CID‑ключевой шрифт CFF при преобразовании шрифта TrueType в CFF. Если true, генерируется CID‑ключевой шрифт CFF, позволяющий сохранить до 65 535 глифов из исходного шрифта TrueType, но без информации о кодировке. Если false, генерируется обычный шрифт CFF, позволяющий сохранить информацию о кодировке, но ограничивая количество закодированных глифов до 255. Значение по умолчанию — true.

**Returns:**
boolean
### getOrdering() {#getOrdering--}
```
public String getOrdering()
```


Возвращает компонент Ordering оператора ROS (Registry, Ordering, Supplement) для сгенерированного CID‑ключевого шрифта CFF. Это значение используется только когда \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() равно true. Значение по умолчанию — \"Identity\".

**Returns:**
java.lang.String
### getRegistry() {#getRegistry--}
```
public String getRegistry()
```


Возвращает компонент Registry оператора ROS (Registry, Ordering, Supplement) для сгенерированного CID‑ключевого шрифта CFF. Это значение используется только когда \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() равно true. Значение по умолчанию — \"Adobe\".

**Returns:**
java.lang.String
### getSupplement() {#getSupplement--}
```
public int getSupplement()
```


Возвращает компонент Supplement оператора ROS (Registry, Ordering, Supplement) для сгенерированного CID‑ключевого шрифта CFF. Это значение используется только когда \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() равно true. Значение по умолчанию — 0.

**Returns:**
int
### getUpdateStringsStrategy() {#getUpdateStringsStrategy--}
```
public CffUpdateStringIndexStrategy getUpdateStringsStrategy()
```


Возвращает стратегию, используемую для обновления строк в структуре CFF String INDEX при преобразовании шрифта из формата TTF в CFF. По умолчанию используется параметр [CffUpdateStringIndexStrategy.SearchForDuplicates](../../com.aspose.font/cffupdatestringindexstrategy\#SearchForDuplicates).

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


Указывает имя шрифта CFF, созданного при преобразовании шрифта TrueType в CFF. Если пусто, используется имя исходного шрифта TrueType.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### setGenerateCIDKeyedFont(boolean value) {#setGenerateCIDKeyedFont-boolean-}
```
public void setGenerateCIDKeyedFont(boolean value)
```


Указывает, следует ли генерировать CID‑ключевой шрифт CFF при преобразовании шрифта TrueType в CFF. Если true, генерируется CID‑ключевой шрифт CFF, позволяющий сохранить до 65 535 глифов из исходного шрифта TrueType, но без информации о кодировке. Если false, генерируется обычный шрифт CFF, позволяющий сохранить информацию о кодировке, но ограничивая количество закодированных глифов до 255. Значение по умолчанию — true.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | boolean |  |

### setOrdering(String value) {#setOrdering-java.lang.String-}
```
public void setOrdering(String value)
```


Указывает компонент Ordering оператора ROS (Registry, Ordering, Supplement) для сгенерированного CID‑ключевого шрифта CFF. Это значение используется только когда \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() равно true. Значение по умолчанию — \"Identity\".

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### setRegistry(String value) {#setRegistry-java.lang.String-}
```
public void setRegistry(String value)
```


Указывает компонент Registry оператора ROS (Registry, Ordering, Supplement) для сгенерированного CID‑ключевого шрифта CFF. Это значение используется только когда \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() равно true. Значение по умолчанию — \"Adobe\".

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | java.lang.String |  |

### setSupplement(int value) {#setSupplement-int-}
```
public void setSupplement(int value)
```


Указывает компонент Supplement оператора ROS (Registry, Ordering, Supplement) для сгенерированного CID‑ключевого шрифта CFF. Это значение используется только когда \#getGenerateCIDKeyedFont().getGenerateCIDKeyedFont() равно true. Значение по умолчанию — 0.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | int |  |

### setUpdateStringsStrategy(CffUpdateStringIndexStrategy value) {#setUpdateStringsStrategy-com.aspose.font.CffUpdateStringIndexStrategy-}
```
public void setUpdateStringsStrategy(CffUpdateStringIndexStrategy value)
```


Указывает стратегию, используемую для обновления строк в структуре CFF String INDEX при преобразовании шрифта из формата TTF в CFF.

**Parameters:**
| Параметр | Тип | Описание |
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
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

