---
title: "AsposeFontGetGlyphNames"
second_title: "Aspose.Font for Node.js via C++"
description: "从字体文件获取信息（元数据）。"
type: docs
url: /zh/nodejs-cpp/glyph/asposefontgetglyphnames/
---
## AsposeFontGetGlyphNames function

_获取字体的字形名称._

```js
function AsposeFontGetGlyphNames(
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
|  | glyphNames | 字形名称 |

### 示例

**Simple example**:
```js
    json = AsposeFontModule.AsposeFontGetGlyphNames(font_file);
    console.log("AsposeFontGetGlyphNames => %O",  json.errorCode == 0 ? "Glyph Names:" + json.glyphNames.join(";") : json.errorText);
```
