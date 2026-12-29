---
title: "AsposeFontGetGlyphCount"
second_title: "Aspose.Font для Node.js через C++"
description: "Получить информацию (метаданные) из файла шрифта."
type: docs
url: /ru/nodejs-cpp/glyph/asposefontgetglyphcount/
---
## AsposeFontGetGlyphCount function

_Получить количество глифов шрифта._

```js
function AsposeFontGetGlyphCount(
    fileBlob,
    fileName
)
```

| Параметр | Тип | Описание |
| --------- | ---- | ----------- |
| fileBlob | Объект Blob | Содержимое исходного шрифта для конвертации. |
| fileName | string | Имя файла. |

### Возвращаемое значение

Объект JSON
| Поле | Описание |
| ----- | ----------- |
|  | errorCode | код ошибки (0 — нет ошибки) |
|  | errorText | текст ошибки ("" — нет ошибки) |
|  | glyphCount | количество глифов |

### Примеры

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphCount(font_file);
    console.log("AsposeFontGetGlyphCount => %O",  json.errorCode == 0 ? "Glyph count:" + json.glyphCount : json.errorText);
```
