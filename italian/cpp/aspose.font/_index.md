---
title: "Aspose::Font namespace"
linktitle: "Aspose::Font"
second_title: "Aspose.Font per C++"
description: "Come utilizzare lo spazio dei nomi Aspose::Font in C++."
type: docs
weight: 100
url: /it/cpp/aspose.font/
---



## Classi

| Classe | Descrizione |
| --- | --- |
| [AssemblyConstants](./assemblyconstants/) | Definisce le costanti che partecipano al controllo della licenza per il componente. In precedenza queste erano definite direttamente come attributi dell'assembly, ma le ho spostate in una classe separata perché nel .NET Compact Framework non posso accedere agli attributi dell'assembly. Ora il codice di licenza, quando compilato per il .NET Compact Framework, utilizza queste costanti al posto degli attributi dell'assembly. |
| [BuildVersionInfo](./buildversioninfo/) | Fornisce informazioni sul nome e sulla versione del prodotto corrente. |
| [CryptoProvider](./cryptoprovider/) |  |
| [Font](./font/) | Rappresenta la classe base [Font](./font/). |
| [FontBBox](./fontbbox/) | Rappresenta il riquadro di delimitazione (BBox) del [Font](./font/). |
| [FontEnvironment](./fontenvironment/) | Fornisce informazioni sull'ambiente e sulla piattaforma corrente. |
| [FontFactory](./fontfactory/) | Contiene funzionalità per aprire font di diversi tipi e altri metodi per creare vari oggetti. |
| [FontMetrics](./fontmetrics/) | Rappresenta le metriche del [Font](./font/). |
| [ICallbackOperationParams](./icallbackoperationparams/) | Progettato per contenere diversi parametri per scenari in cui viene utilizzata l'interfaccia [ICallbackStartEndOperations](./icallbackstartendoperations/). |
| [ICallbackStartEndOperations](./icallbackstartendoperations/) | Progettato per essere utilizzato in scenari in cui una certa logica deve essere eseguita prima dell'inizio del metodo e dopo la fine del metodo. I parametri per [StartCallbackOperation(ICallbackOperationParams)](../) e [EndCallbackOperation(ICallbackOperationParams)](../) devono essere definiti dalle classi che devono ereditare l'interfaccia [ICallbackOperationParams](./icallbackoperationparams/). |
| [IEncodingParameters](./iencodingparameters/) | Interfaccia [Common](../aspose.font.common/) per supportare i parametri di codifica. Alcuni tipi di [Font](./font/) possono avere più algoritmi/mappature di codifica. Pertanto, questa interfaccia dovrebbe essere utilizzata per creare parametri concreti di codifica del font. |
| [IFont](./ifont/) | Dichiara funzionalità comuni per tutti i formati di font. Implementata dalle classi [Font](./font/). |
| [IFontDefinitionParser](./ifontdefinitionparser/) | Interfaccia [Common](../aspose.font.common/) per i parser di file di font. |
| [IFontEncoding](./ifontencoding/) | Definisce un'interfaccia per la codifica del [Font](./font/). |
| [IFontEnvironmentSettings](./ifontenvironmentsettings/) | Rappresenta le funzionalità relative alle impostazioni comuni a tutti i Font, create dalla libreria [Aspose.Font](./) nella sessione corrente. |
| [IFontMetrics](./ifontmetrics/) | Definisce un'interfaccia per gli strumenti di metriche del [Font](./font/). |
| [IFontRendering](./ifontrendering/) | Rappresenta un [Font](./font/). |
| [IFontSaver](./ifontsaver/) | Definisce un'interfaccia per la funzionalità di salvataggio del [Font](./font/). |
| [IFontSource](./ifontsource/) | rappresenta una sorgente di font, spesso è una collezione di font, ad esempio file ttc, cartelle, ecc. |
| [IFontSubset](./ifontsubset/) | Rappresenta l'interfaccia di sottoinsieme del font. |
| [IStreamFontParser](./istreamfontparser/) | Progettato per analizzare i font basandosi sui byte di flusso, forniti dall'oggetto Stream. |
| [ISupportsNameAddressing](./isupportsnameaddressing/) | Definisce membri specifici per le codifiche che supportano l'indirizzamento dei nomi dei glifi. |
| [IUnicodeList](./iunicodelist/) | Rappresenta l'elenco Unicode. |
| [License](./license/) | Fornisce metodi per licenziare il componente. |
| [Metered](./metered/) | Fornisce metodi per impostare la chiave a consumo. |
| [MeteredBillingService](./meteredbillingservice/) | Questa classe interna è usata per gestire lo stato a consumo del cliente. |
| [MeteredCountService](./meteredcountservice/) | Questa classe interna è usata per gestire i dati di consumo del cliente, l'unità è MB. |
| [MultiLanguageString](./multilanguagestring/) | Rappresenta una stringa multilingua. |
| [NameToCodeMap](./nametocodemap/) | Rappresenta una mappa nome-codice. |
| [TransformationMatrix](./transformationmatrix/) | Represents 3x3 transformation matrix | A B 0 |  | C D 0 |  | TX TY 1 | . |
## Enums

| Enum | Descrizione |
| --- | --- |
| [EditionType](./editiontype/) | Specifica il tipo di edizione della licenza. |
| [FontSavingFormats](./fontsavingformats/) | Specifica il tipo di [Font](./font/). |
| [FontStyle](./fontstyle/) | Specifica lo stile di [Font](./font/). |
| [FontType](./fonttype/) | Specifica il tipo di [Font](./font/). |
| [LicenseState](./licensestate/) | Rappresenta gli stati possibili della licenza. |
| [MeteredState](./meteredstate/) | Rappresenta gli stati possibili a consumo. |
## Functions

| Funzione | Descrizione |
| --- | --- |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator!= | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
| operator== | System.Collections.Generic.List`1[Doxygen2HugoConverter.Markup.SimpleMarkupEntry] |
