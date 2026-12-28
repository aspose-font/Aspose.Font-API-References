---
title: "AsposeFontGetMetrics"
second_title: "Aspose.Font for Node.js via C++"
description: "从字体文件获取信息（元数据）。"
type: docs
url: /zh/nodejs-cpp/glyph/asposefontgetmetrics/
---
## FontGetFontMetrics function

_获取字体的字形计数._

```js
function AsposeFontGetMetrics(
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
|  | 度量 | JSON 对象 |
| * 上升 |
| * 下降 |
| * 行间距 |
| * 最大前进宽度 |
| * 最小左侧间距 |
| * 最小右侧间距 |
| * x最大范围 |

### 示例

*Simple example**:
```js
    const json = AsposeFontModule.AsposeFontGetMetrics(font_file);
    console.log("AsposeFontGetMetrics => %O",  json.errorCode == 0 ? JSON.parse(JSON.stringify(json).replace('"errorCode":0,"errorText":"",','')) : json.errorText);
```

