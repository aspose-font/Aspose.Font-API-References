---
title: "Clase Version16Dot16"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.TtfCommon.Version16Dot16. Representa el tipo de dato Version16Dot16"
type: docs
weight: 1010
url: /es/net/aspose.font.ttfcommon/version16dot16/
---
## Version16Dot16 class

Representa el tipo de datos Version16Dot16

```csharp
public class Version16Dot16 : ICloneable
```

## Constructores

| Nombre | Descripción |
| --- | --- |
| [Version16Dot16](version16dot16/#constructor)() | Constructor |
| [Version16Dot16](version16dot16/#constructor_1)(ushort, ushort) | Constructor |

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [MajorNumber](../../aspose.font.ttfcommon/version16dot16/majornumber/) { get; set; } | Obtiene o establece el número de versión mayor. El valor solo tiene sentido en notación hexadecimal, por ejemplo la versión 0.5 para 'maxp' en los archivos de fuentes reales son 4 bytes: {0, 0, 80, 0}, que tiene la representación hexadecimal 0x00005000. Después de leer esta versión del archivo de fuente, los números mayor y menor para el objeto `Version16Dot16` serán 0 y 20480 respectivamente. Y estos valores en forma hexadecimal son 0x0000 y 0x5000. |
| [MinorNumber](../../aspose.font.ttfcommon/version16dot16/minornumber/) { get; set; } | Obtiene o establece el número de versión menor. El valor solo tiene sentido en notación hexadecimal, por ejemplo la versión 0.5 para 'maxp' en los archivos de fuentes reales son 4 bytes: {0, 0, 80, 0}, que tiene la representación hexadecimal 0x00005000. Después de leer esta versión del archivo de fuente, los números mayor y menor para el objeto `Version16Dot16` serán 0 y 20480 respectivamente. Y estos valores en forma hexadecimal son 0x0000 y 0x5000. |
| [RawBytes](../../aspose.font.ttfcommon/version16dot16/rawbytes/) { get; } | Obtiene todos los bits sin procesar del número de versión Version16Dot16 como una matriz de bytes de tamaño 4 bytes. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| virtual [Clone](../../aspose.font.ttfcommon/version16dot16/clone/)() | Crea una copia del objeto `Version16Dot16`. |
| override [ToString](../../aspose.font.ttfcommon/version16dot16/tostring/)() | Devuelve el valor de la versión como una cadena formateada. Por ejemplo \"0.5\", \"1.1\", \"3.0\", etc. |

### Ver también

* namespace [Aspose.Font.TtfCommon](../../aspose.font.ttfcommon/)
* assembly [Aspose.Font](../../)


