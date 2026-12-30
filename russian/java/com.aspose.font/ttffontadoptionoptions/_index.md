---
title: "TtfFontAdoptionOptions"
second_title: "Справочник API Aspose.Font для Java"
description: "Определяет способ создания шрифтов"
type: docs
weight: 103
url: /ru/java/com.aspose.font/ttffontadoptionoptions/
---
**Inheritance:**
java.lang.Object, [com.aspose.font.FontAdoptionOptions](../../com.aspose.font/fontadoptionoptions)
```
public class TtfFontAdoptionOptions extends FontAdoptionOptions
```

Определяет способ создания шрифтов
## Конструкторы

| Конструктор | Описание |
| --- | --- |
| [TtfFontAdoptionOptions()](#TtfFontAdoptionOptions--) | Создает новый объект адаптации шрифта |
| [TtfFontAdoptionOptions(boolean adoptHinting)](#TtfFontAdoptionOptions-boolean-) | Создает новый объект адаптации шрифта |
| [TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)](#TtfFontAdoptionOptions-boolean-boolean-) | Создает новый объект адаптации шрифта |
## Методы

| Метод | Описание |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [getAdoptHinting()](#getAdoptHinting--) | Устанавливает параметр для применения общих структур хинтинга при создании нового шрифта |
| [getClass()](#getClass--) |  |
| [hashCode()](#hashCode--) |  |
| [isCopyFontDefinition()](#isCopyFontDefinition--) | Когда включено, указывает, что объект FontDefinition должен быть скопирован из исходного шрифта. |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [setAdoptHinting(boolean value)](#setAdoptHinting-boolean-) |  |
| [setCopyFontDefinition(boolean copyFontDefinition)](#setCopyFontDefinition-boolean-) | Когда включено, указывает, что объект FontDefinition должен быть скопирован из исходного шрифта. |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### TtfFontAdoptionOptions() {#TtfFontAdoptionOptions--}
```
public TtfFontAdoptionOptions()
```


Создает новый объект адаптации шрифта

### TtfFontAdoptionOptions(boolean adoptHinting) {#TtfFontAdoptionOptions-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting)
```


Создает новый объект адаптации шрифта

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| adoptHinting | boolean | определяет поведение для случая, когда общие структуры хинтинга могут быть приняты при создании нового шрифта; если true — общие структуры хинтинга должны быть приняты |

### TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition) {#TtfFontAdoptionOptions-boolean-boolean-}
```
public TtfFontAdoptionOptions(boolean adoptHinting, boolean copyFontDefinition)
```


Создает новый объект адаптации шрифта

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| adoptHinting | boolean | определяет поведение для случая, когда общие структуры хинтинга могут быть приняты при создании нового шрифта; если true — общие структуры хинтинга должны быть приняты. |
| copyFontDefinition | boolean | Указывает копировать объект FontDefinition из оригинального шрифта. |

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
### getAdoptHinting() {#getAdoptHinting--}
```
public boolean getAdoptHinting()
```


Устанавливает параметр для применения общих структур хинтинга при создании нового шрифта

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


Когда включено, указывает, что объект FontDefinition должен быть скопирован из исходного шрифта. По умолчанию объект FontDefinition не копируется при создании нового TrueType шрифта из оригинала, поскольку вновь созданный шрифт не является 100 % копией оригинала, что может привести к логической несогласованности, когда шрифты не идентичны, но их объекты FontDefinition совпадают. Однако во многих сценариях создания шрифтов необходимо сохранять информацию FontDefinition из исходного шрифта, и этот флаг предоставляет такую возможность. Устанавливая его, вы принимаете риск возможной логической несогласованности, описанной выше. По умолчанию — false.

**Returns:**
boolean — true, если копирование определения шрифта включено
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
| Параметр | Тип | Описание |
| --- | --- | --- |
| значение | boolean |  |

### setCopyFontDefinition(boolean copyFontDefinition) {#setCopyFontDefinition-boolean-}
```
public void setCopyFontDefinition(boolean copyFontDefinition)
```


Когда включено, указывает, что объект FontDefinition должен быть скопирован из исходного шрифта. По умолчанию объект FontDefinition не копируется при создании нового TrueType шрифта из оригинала, поскольку вновь созданный шрифт не является 100 % копией оригинала, что может привести к логической несогласованности, когда шрифты не идентичны, но их объекты FontDefinition совпадают. Однако во многих сценариях создания шрифтов необходимо сохранять информацию FontDefinition из исходного шрифта, и этот флаг предоставляет такую возможность. Устанавливая его, вы принимаете риск возможной логической несогласованности, описанной выше. По умолчанию — false.

**Parameters:**
| Параметр | Тип | Описание |
| --- | --- | --- |
| copyFontDefinition | boolean | значение для установки |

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

