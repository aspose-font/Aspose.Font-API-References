---
title: "NameId"
second_title: "Riferimento API di Aspose.Font per Java"
description: "Rappresenta l'enumerazione NameId."
type: docs
weight: 70
url: /it/java/com.aspose.font/nameid/
---
**Inheritance:**
java.lang.Object
```
public final class NameId
```

Rappresenta l'enumerazione NameId.
## Campi

| Campo | Descrizione |
| --- | --- |
| [CompatibleFull](#CompatibleFull) | 18 Compatibile completo (solo Macintosh); su Macintosh, il nome del menu è costruito utilizzando la risorsa Font. |
| [CopyrightNotice](#CopyrightNotice) | 0 Avviso di copyright. |
| [DarkBackground](#DarkBackground) | Questo ID, se utilizzato nella CPAL table\\u2019s Palette Labels Array, specifica che la tavolozza dei colori corrispondente nella CPAL table è appropriata per l'uso con il font quando viene visualizzato su uno sfondo scuro come il nero |
| [Description](#Description) | 10 Descrizione; descrizione del carattere tipografico. |
| [DesignerName](#DesignerName) | 9 Designer; nome del designer del carattere tipografico. |
| [FontFamily](#FontFamily) | 1 Famiglia del font. |
| [FontSubfamily](#FontSubfamily) | 2 Sottofamiglia del font. |
| [FullName](#FullName) | 4 Nome completo del font. |
| [LicenseDescription](#LicenseDescription) | 13 Descrizione della licenza; descrizione di come il font può essere legalmente utilizzato, o diversi scenari di esempio per l'uso con licenza. |
| [LicenseInfoUrl](#LicenseInfoUrl) | 14 URL delle informazioni sulla licenza, dove è possibile trovare ulteriori informazioni sulla licenza. |
| [LightBackground](#LightBackground) | Questo ID, se utilizzato nella CPAL table\\u2019s Palette Labels Array, specifica che la tavolozza dei colori corrispondente nella CPAL table è appropriata per l'uso con il font quando viene visualizzato su uno sfondo chiaro come il bianco |
| [ManufacturerName](#ManufacturerName) | 8 Nome del produttore. |
| [PostScriptCID](#PostScriptCID) | La sua presenza in un font significa che il nameID 6 contiene un nome di font PostScript destinato ad essere usato con l'invocazione \\u201ccomposefont\\u201d per richiamare il font in un interprete PostScript. |
| [PostScriptName](#PostScriptName) | 6 Nome PostScript del font. |
| [PreferredFamily](#PreferredFamily) | 15 Riservato 16 Famiglia preferita (solo Windows); in Windows, il nome della Famiglia è visualizzato nel menu Font; il nome della Sottofamiglia è presentato come nome dello Stile. |
| [PreferredSubfamily](#PreferredSubfamily) | 17 Sottofamiglia preferita (solo Windows); in Windows, il nome della Famiglia è visualizzato nel menu Font; il nome della Sottofamiglia è presentato come nome dello Stile. |
| [SampleText](#SampleText) | 19 Testo di esempio. |
| [TrademarkNotice](#TrademarkNotice) | 7 Avviso di marchio. |
| [UniqueFontId](#UniqueFontId) | 3 Specifica Apple: Identificazione univoca della sottofamiglia. 3 Specifica MS: Identificatore univoco del carattere. |
| [UrlDesigner](#UrlDesigner) | 12 URL del progettista del carattere (con protocollo, ad es., http://, ftp://) |
| [UrlVendor](#UrlVendor) | 11 URL del fornitore del carattere (con protocollo, ad es., http://, ftp://). |
| [VariationsPostScriptNamePrefix](#VariationsPostScriptNamePrefix) | Se presente in un carattere variabile, può essere usato come prefisso della famiglia nell'algoritmo di generazione del nome PostScript per i caratteri a variazione. |
| [Version](#Version) | 5 Versione della tabella dei nomi. |
| [WwsFamilyName](#WwsFamilyName) | Utilizzato per fornire un nome di famiglia conforme a WWS nel caso in cui le voci per gli ID 16 e 17 non siano conformi al modello WWS. |
| [WwsSubfamilyName](#WwsSubfamilyName) | Usato in combinazione con l'ID 21, questo ID fornisce un nome di sottofamiglia conforme a WWS (che riflette solo gli attributi di peso, larghezza e inclinazione) nel caso in cui le voci per gli ID 16 e 17 non siano conformi al modello WWS. |
## Metodi

| Metodo | Descrizione |
| --- | --- |
| [equals(Object arg0)](#equals-java.lang.Object-) |  |
| [fromId(int id)](#fromId-int-) | Crea un ID nome a partire da un valore intero. |
| [getClass()](#getClass--) |  |
| [getId()](#getId--) | Ottieni il valore intero. |
| [hashCode()](#hashCode--) |  |
| [notify()](#notify--) |  |
| [notifyAll()](#notifyAll--) |  |
| [toString()](#toString--) |  |
| [wait()](#wait--) |  |
| [wait(long arg0)](#wait-long-) |  |
| [wait(long arg0, int arg1)](#wait-long-int-) |  |
### CompatibleFull {#CompatibleFull}
```
public static final NameId CompatibleFull
```


18 Compatibile Completo (solo Macintosh); su Macintosh, il nome del menu è costruito usando la risorsa del carattere. Questo di solito corrisponde al Nome Completo. Se desideri che il nome del carattere appaia diverso dal Nome Completo, puoi inserire il Nome Compatibile Completo nell'ID 18. Questo nome non è usato dal Mac OS stesso, ma può essere usato dagli sviluppatori di applicazioni (ad es., Adobe).

### CopyrightNotice {#CopyrightNotice}
```
public static final NameId CopyrightNotice
```


0 Avviso di copyright.

### DarkBackground {#DarkBackground}
```
public static final NameId DarkBackground
```


Questo ID, se utilizzato nella CPAL table\\u2019s Palette Labels Array, specifica che la tavolozza dei colori corrispondente nella CPAL table è appropriata per l'uso con il font quando viene visualizzato su uno sfondo scuro come il nero

### Description {#Description}
```
public static final NameId Description
```


10 Descrizione; descrizione del tipo di carattere. Può contenere informazioni di revisione, raccomandazioni d'uso, storia, caratteristiche, ecc.

### DesignerName {#DesignerName}
```
public static final NameId DesignerName
```


9 Designer; nome del designer del carattere tipografico.

### FontFamily {#FontFamily}
```
public static final NameId FontFamily
```


1 Famiglia del carattere. Questa stringa è il nome della famiglia del carattere che l'utente vede sulle piattaforme Macintosh.

### FontSubfamily {#FontSubfamily}
```
public static final NameId FontSubfamily
```


2 Sottofamiglia del carattere. Questa stringa è la sottofamiglia del carattere che l'utente vede sulle piattaforme Macintosh.

### FullName {#FullName}
```
public static final NameId FullName
```


4 Nome completo del font.

### LicenseDescription {#LicenseDescription}
```
public static final NameId LicenseDescription
```


13 Descrizione della licenza; descrizione di come il carattere può essere usato legalmente, o diversi scenari di esempio per l'uso con licenza. Questo campo dovrebbe essere scritto in linguaggio semplice, non in termini legali.

### LicenseInfoUrl {#LicenseInfoUrl}
```
public static final NameId LicenseInfoUrl
```


14 URL delle informazioni sulla licenza, dove è possibile trovare ulteriori informazioni sulla licenza.

### LightBackground {#LightBackground}
```
public static final NameId LightBackground
```


Questo ID, se utilizzato nella CPAL table\\u2019s Palette Labels Array, specifica che la tavolozza dei colori corrispondente nella CPAL table è appropriata per l'uso con il font quando viene visualizzato su uno sfondo chiaro come il bianco

### ManufacturerName {#ManufacturerName}
```
public static final NameId ManufacturerName
```


8 Nome del produttore.

### PostScriptCID {#PostScriptCID}
```
public static final NameId PostScriptCID
```


La sua presenza in un font significa che il nameID 6 contiene un nome di font PostScript destinato ad essere usato con l'invocazione \\u201ccomposefont\\u201d per richiamare il font in un interprete PostScript.

### PostScriptName {#PostScriptName}
```
public static final NameId PostScriptName
```


6 Nome PostScript del carattere. Nota: Un carattere può avere un solo nome PostScript e quel nome deve essere ASCII.

### PreferredFamily {#PreferredFamily}
```
public static final NameId PreferredFamily
```


15 Riservato 16 Famiglia Preferita (solo Windows); in Windows, il nome della Famiglia è visualizzato nel menu dei caratteri; il nome della Sottofamiglia è presentato come nome dello Stile. Per ragioni storiche, le famiglie di caratteri hanno contenuto un massimo di quattro stili, ma i progettisti di caratteri possono raggruppare più di quattro caratteri in un'unica famiglia. Gli ID Famiglia Preferita e Sottofamiglia Preferita consentono ai progettisti di includere i raggruppamenti di famiglia/sottofamiglia preferiti. Questi ID sono presenti solo se sono diversi dagli ID 1 e 2.

### PreferredSubfamily {#PreferredSubfamily}
```
public static final NameId PreferredSubfamily
```


17 Sottofamiglia Preferita (solo Windows); in Windows, il nome della Famiglia è visualizzato nel menu dei caratteri; il nome della Sottofamiglia è presentato come nome dello Stile. Per ragioni storiche, le famiglie di caratteri hanno contenuto un massimo di quattro stili, ma i progettisti di caratteri possono raggruppare più di quattro caratteri in un'unica famiglia. Gli ID Famiglia Preferita e Sottofamiglia Preferita consentono ai progettisti di includere i raggruppamenti di famiglia/sottofamiglia preferiti. Questi ID sono presenti solo se sono diversi dagli ID 1 e 2.

### SampleText {#SampleText}
```
public static final NameId SampleText
```


19 Testo di esempio. Questo può essere il nome del carattere, o qualsiasi altro testo che il progettista ritiene il miglior esempio per mostrare l'aspetto del carattere.

### TrademarkNotice {#TrademarkNotice}
```
public static final NameId TrademarkNotice
```


7 Avviso di marchio.

### UniqueFontId {#UniqueFontId}
```
public static final NameId UniqueFontId
```


3 Specifica Apple: Identificazione univoca della sottofamiglia. 3 Specifica MS: Identificatore univoco del carattere.

### UrlDesigner {#UrlDesigner}
```
public static final NameId UrlDesigner
```


12 URL del progettista del carattere (con protocollo, ad es., http://, ftp://)

### UrlVendor {#UrlVendor}
```
public static final NameId UrlVendor
```


11 URL del fornitore del carattere (con protocollo, ad es., http://, ftp://). Se un numero di serie unico è incorporato nell'URL, può essere usato per registrare il carattere.

### VariationsPostScriptNamePrefix {#VariationsPostScriptNamePrefix}
```
public static final NameId VariationsPostScriptNamePrefix
```


Se presente in un carattere variabile, può essere usato come prefisso della famiglia nell'algoritmo di generazione del nome PostScript per i caratteri a variazione.

### Version {#Version}
```
public static final NameId Version
```


5 Versione della tabella dei nomi.

### WwsFamilyName {#WwsFamilyName}
```
public static final NameId WwsFamilyName
```


Utilizzato per fornire un nome di famiglia conforme a WWS nel caso in cui le voci per gli ID 16 e 17 non siano conformi al modello WWS.

### WwsSubfamilyName {#WwsSubfamilyName}
```
public static final NameId WwsSubfamilyName
```


Usato in combinazione con l'ID 21, questo ID fornisce un nome di sottofamiglia conforme a WWS (che riflette solo gli attributi di peso, larghezza e inclinazione) nel caso in cui le voci per gli ID 16 e 17 non siano conformi al modello WWS.

### equals(Object arg0) {#equals-java.lang.Object-}
```
public boolean equals(Object arg0)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | java.lang.Object |  |

**Returns:**
boolean
### fromId(int id) {#fromId-int-}
```
public static NameId fromId(int id)
```


Crea un ID nome a partire da un valore intero.

**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| id | int | Un valore intero. |

**Returns:**
[NameId](../../com.aspose.font/nameid) - The name id.
### getClass() {#getClass--}
```
public final native Class<?> getClass()
```




**Returns:**
java.lang.Class<?>
### getId() {#getId--}
```
public int getId()
```


Ottieni il valore intero.

**Returns:**
int - Il valore intero.
### hashCode() {#hashCode--}
```
public native int hashCode()
```




**Returns:**
int
### notify() {#notify--}
```
public final native void notify()
```




### notifyAll() {#notifyAll--}
```
public final native void notifyAll()
```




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
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |

### wait(long arg0, int arg1) {#wait-long-int-}
```
public final void wait(long arg0, int arg1)
```




**Parameters:**
| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| arg0 | long |  |
| arg1 | int |  |

