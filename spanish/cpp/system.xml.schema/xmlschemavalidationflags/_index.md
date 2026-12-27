---
title: "System::Xml::Schema::XmlSchemaValidationFlags enumeración"
linktitle: "XmlSchemaValidationFlags"
second_title: "Aspose.Font para C++"
description: "System::Xml::Schema::XmlSchemaValidationFlags enumeración. Especifica opciones de validación de esquemas utilizadas por las clases XmlSchemaValidator y XmlReader en C++."
type: docs
weight: 7900
url: /es/cpp/system.xml.schema/xmlschemavalidationflags/
---
## XmlSchemaValidationFlags enum


Especifica opciones de validación de esquemas utilizadas por las clases [XmlSchemaValidator](../xmlschemavalidator/) y [XmlReader](../../system.xml/xmlreader/).

```cpp
enum class XmlSchemaValidationFlags
```

### Valores

| Nombre | Valor | Descripción |
| --- | --- | --- |
| Ninguno | 0 | No procese restricciones de identidad, esquemas en línea, indicaciones de ubicación de esquemas, ni informe advertencias de validación de esquemas. |
| ProcessInlineSchema | 1 | Procesar esquemas en línea encontrados durante la validación. |
| ProcessSchemaLocation | 2 | Procesar indicaciones de ubicación de esquemas (**xsi:schemaLocation**, **xsi:noNamespaceSchemaLocation**) encontradas durante la validación. |
| ReportValidationWarnings | 4 | Informar advertencias de validación de esquemas encontradas durante la validación. |
| ProcessIdentityConstraints | 8 | Procesar restricciones de identidad (**xs:ID**, **xs:IDREF**, **xs:key**, **xs:keyref**, **xs:unique**) encontradas durante la validación. |
| AllowXmlAttributes | 16 | Permitir atributos xml:* incluso si no están definidos en el esquema. Los atributos serán validados según su tipo de datos. |

## Ver también

* Namespace [System::Xml::Schema](../)
* Library [Aspose.Font for C++](../../)
