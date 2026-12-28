---
title: "AsposeFontGetGlyphCount"
second_title: "Aspose.Font for Node.js via C++"
description: "从字体文件获取信息（元数据）。"
type: docs
url: /zh/nodejs-cpp/glyph/asposefontgetglyphcount/
---
## AsposeFontGetGlyphCount function

_获取字体的字形计数._

```js
function AsposeFontGetGlyphCount(
    fileBlob,
    fileName
)
```

| 参数 | 类型 | 描述 |
| --------- | ---- | ----------- |
| fileBlob | Blob 对象 | 用于转换的源字体内容。 |
| fileName | 字符串 | 文件名。 |

### 返回值

JSON 对象
| 字段 | 描述 |
| ----- | ----------- |
|  | errorCode | 错误代码（0 表示无错误） |
|  | errorText | 错误文本（"" 表示无错误） |
|  | glyphCount | 字形计数 |

### 示例

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphCount(font_file);
    console.log("AsposeFontGetGlyphCount => %O",  json.errorCode == 0 ? "Glyph count:" + json.glyphCount : json.errorText);
```
