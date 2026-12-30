---
title: "Classe FontDefinition"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Aspose.Font.Sources.FontDefinition class. Rappresenta la definizione del set di file di carattere. Questa classe contiene campi che non sono correlati ai dati interni del carattere. Questi campi descrivono il posizionamento del carattere e altri dati necessari per caricare il carattere da qualche fonte di file di carattere, memoria, ecc."
type: docs
weight: 770
url: /it/net/aspose.font.sources/fontdefinition/
---
## FontDefinition class

Rappresenta la definizione del set di file Font. Questa classe contiene campi che non sono correlati ai dati interni del font. Questi campi descrivono il posizionamento del font e altri dati necessari per caricare il font da qualche fonte di font (file, memoria, ecc).

```csharp
public class FontDefinition
```

## Costruttori

| Nome | Descrizione |
| --- | --- |
| [FontDefinition](fontdefinition/#constructor)(FontType, FontFileDefinition) | Crea una definizione di carattere a file singolo. |
| [FontDefinition](fontdefinition/#constructor_1)(FontType, FontFileDefinition[]) | Crea una definizione di carattere a più file. |
| [FontDefinition](fontdefinition/#constructor_2)(FontType, StreamSource) | Crea una definizione di carattere a file singolo. |
| [FontDefinition](fontdefinition/#constructor_3)(FontType, string, StreamSource) | Crea una definizione di carattere a file singolo. |
| [FontDefinition](fontdefinition/#constructor_6)(string, FontType, FontFileDefinition) | Crea una definizione di carattere a file singolo. |
| [FontDefinition](fontdefinition/#constructor_4)(MultiLanguageString, MultiLanguageString, FontType, FontFileDefinition) | Crea una definizione di carattere a più file. |
| [FontDefinition](fontdefinition/#constructor_5)(MultiLanguageString, MultiLanguageString, FontType, FontFileDefinition[]) | Crea una definizione di carattere a più file. |
| [FontDefinition](fontdefinition/#constructor_7)(string, FontType, string, StreamSource) | Crea una definizione di carattere a file singolo. |
| [FontDefinition](fontdefinition/#constructor_8)(string, string, FontType, FontFileDefinition) | Crea una definizione di carattere a file singolo. |
| [FontDefinition](fontdefinition/#constructor_9)(string, string, FontType, FontFileDefinition[]) | Crea una definizione di carattere a più file. |

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [FileDefinitions](../../aspose.font.sources/fontdefinition/filedefinitions/) { get; } | Ottiene la collezione delle definizioni dei file. |
| virtual [FontName](../../aspose.font.sources/fontdefinition/fontname/) { get; } | Restituisce il nome del carattere. |
| virtual [FontNames](../../aspose.font.sources/fontdefinition/fontnames/) { get; } | Ottiene i nomi del carattere come un [`MultiLanguageString`](../../aspose.font/multilanguagestring/). |
| [FontType](../../aspose.font.sources/fontdefinition/fonttype/) { get; } | Ottiene il tipo di carattere. |
| virtual [PostscriptName](../../aspose.font.sources/fontdefinition/postscriptname/) { get; } | Ottiene il nome del carattere postscript. |
| [PostscriptNames](../../aspose.font.sources/fontdefinition/postscriptnames/) { get; } | Ottiene i nomi del carattere postscript come un [`MultiLanguageString`](../../aspose.font/multilanguagestring/). |

## Metodi

| Nome | Descrizione |
| --- | --- |
| static [Open](../../aspose.font.sources/fontdefinition/open/#open)(StreamSource, FontType) | Restituisce FontDefinition per la sorgente dello stream del carattere e il tipo di carattere. |
| static [Open](../../aspose.font.sources/fontdefinition/open/#open_1)(string, FontType) | Restituisce FontDefinition per il file di carattere e il tipo di carattere. |

### Vedi anche

* namespace [Aspose.Font.Sources](../../aspose.font.sources/)
* assembly [Aspose.Font](../../)


