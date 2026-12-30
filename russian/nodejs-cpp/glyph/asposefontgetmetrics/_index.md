---
title: "AsposeFontGetMetrics"
second_title: "Aspose.Font для Node.js через C++"
description: "Получить информацию (метаданные) из файла шрифта."
type: docs
url: /ru/nodejs-cpp/glyph/asposefontgetmetrics/
---
## FontGetFontMetrics function

_Получить количество глифов шрифта._

```js
function AsposeFontGetMetrics(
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
|  | метрики | Объект JSON |
| * восхождение |
| * спуск |
| * промежуток строк |
| * максимальная ширина продвижения |
| * минимальный левый отступ |
| * минимальный правый отступ |
| * максимальное расширение по X |

### Примеры

*Simple example**:
```js
    const json = AsposeFontModule.AsposeFontGetMetrics(font_file);
    console.log("AsposeFontGetMetrics => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
```

