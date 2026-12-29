---
title: "System::Globalization::CultureInfo Klasse"
linktitle: "CultureInfo"
second_title: "Aspose.Font für C++"
description: "System::Globalization::CultureInfo Klasse. Sammlung kulturabhängiger Werte und Algorithmen. Setter‑Operationen sind nur bei nicht schreibgeschützten Objekten aktiviert. Objekte dieser Klasse sollten nur mit der System::MakeObject()‑Funktion alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen System::SmartPtr‑Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen in C++ zu übergeben."
type: docs
weight: 500
url: /de/cpp/system.globalization/cultureinfo/
---
## CultureInfo class


Sammlung kulturabhängiger Werte und Algorithmen. Setter‑Operationen sind nur bei nicht schreibgeschützten Objekten aktiviert. Objekte dieser Klasse sollten nur mit der [System::MakeObject()](../../system/makeobject/)‑Funktion alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../../system/smartptr/)‑Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

```cpp
class CultureInfo : public virtual System::Object,
                    public System::IFormatProvider,
                    public System::ICloneable
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [ClearCachedData](./clearcacheddata/)() | Aktualisiert zwischengespeicherte Kulturdaten. |
| [Clone](./clone/)() override | Klonen von Kulturinformationen. |
| static [CreateSpecificCulture](./createspecificculture/)(const String\&) | Erstellt eine Kultur anhand des Namens. |
| explicit [CultureInfo](./cultureinfo/)(int) | RTTI-Informationen. |
| [CultureInfo](./cultureinfo/)(int, bool) | Konstruktor. |
| explicit [CultureInfo](./cultureinfo/)(const String\&) | Konstruktor. |
| [CultureInfo](./cultureinfo/)(const String\&, bool) | Konstruktor. |
| [CultureInfo](./cultureinfo/)(std::nullptr_t) | Wirft immer ArgumentNullException. |
| [Equals](./equals/)(SharedPtr\<Object\>) override | Vergleicht Objekte. |
| virtual [get_Calendar](./get_calendar/)() const | Liefert den vom Kultur verwendeten Kalender. |
| virtual [get_CompareInfo](./get_compareinfo/)() const | Liefert den String-Vergleicher, der den Kulturregeln entspricht. |
| [get_CultureTypes](./get_culturetypes/)() const | Liefert die bitweise Verknüpfung der Kulturtypen, die die aktuelle Kultur beschreiben. |
| static [get_CurrentCulture](./get_currentculture/)() | Liefert die für den aktuellen Thread eingestellte Kultur. |
| static [get_CurrentUICulture](./get_currentuiculture/)() | Liefert die UI‑Kultur des aktuellen Threads. |
| virtual [get_DateTimeFormat](./get_datetimeformat/)() const | Liefert Datumsformatinformationen. |
| static [get_DefaultThreadCurrentCulture](./get_defaultthreadcurrentculture/)() | Ermittelt die Standardkultur in der aktuellen Anwendungsdomäne. |
| static [get_DefaultThreadCurrentUICulture](./get_defaultthreadcurrentuiculture/)() | Ermittelt die Standard-UI-Kultur in der aktuellen Anwendungsdomäne. |
| virtual [get_DisplayName](./get_displayname/)() const | Ermittelt den Anzeigenamen der Kultur. |
| virtual [get_EnglishName](./get_englishname/)() const | Ermittelt den englischen Namen der Kultur. |
| [get_IetfLanguageTag](./get_ietflanguagetag/)() const | Ermittelt den RFC‑4646‑Namen für eine Sprache. |
| static [get_InstalledUICulture](./get_installeduiculture/)() | Ermittelt die mit dem Betriebssystem installierte Kultur. |
| static [get_InvariantCulture](./get_invariantculture/)() | Ermittelt die invariant Kultur. |
| virtual [get_IsNeutralCulture](./get_isneutralculture/)() const | Überprüft, ob die Kultur neutral ist. |
| [get_IsReadOnly](./get_isreadonly/)() const | Überprüft, ob das Kulturobjekt schreibgeschützt ist. |
| virtual [get_KeyboardLayoutId](./get_keyboardlayoutid/)() const | Ermittelt die aktive Eingabe‑Locale‑Kennung. |
| virtual [get_LCID](./get_lcid/)() const | Ermittelt die Kulturkennung. |
| virtual [get_Name](./get_name/)() const | Ermittelt den Namen der Kultur. |
| virtual [get_NativeName](./get_nativename/)() const | Ermittelt den nativen Namen der Kultur. |
| virtual [get_NumberFormat](./get_numberformat/)() const | Ermittelt Informationen zum Zahlenformat. |
| virtual [get_OptionalCalendars](./get_optionalcalendars/)() const | Liste der Kalender, die mit der Kultur verwendet werden können. |
| virtual [get_Parent](./get_parent/)() const | Ermittelt die übergeordnete Kultur. |
| virtual [get_TextInfo](./get_textinfo/)() const | Ermittelt die von der Kultur verwendeten Textparameter. |
| virtual [get_ThreeLetterISOLanguageName](./get_threeletterisolanguagename/)() const | Ermittelt den dreibuchstabigen ISO‑639‑2‑Sprachcode. |
| virtual [get_ThreeLetterWindowsLanguageName](./get_threeletterwindowslanguagename/)() const | Ermittelt den dreibuchstabigen Code für die Sprache, wie in der [Windows](../../system.windows/)‑API definiert. |
| virtual [get_TwoLetterISOLanguageName](./get_twoletterisolanguagename/)() const | Ermittelt den zweibuchstabigen ISO‑Sprachnamen, der mit der Kultur verknüpft ist. |
| [get_UseUserOverride](./get_useuseroverride/)() const | Ermittelt ein Flag, das angibt, ob die [CultureInfo](./) benutzerdefinierte Kultureinstellungen verwendet. |
| [GetConsoleFallbackUICulture](./getconsolefallbackuiculture/)() const | Ermittelt eine alternative Kultur, die für Konsolenanwendungen geeignet ist. |
| static [GetCultureInfo](./getcultureinfo/)(const String\&) | Ermittelt die Kultur anhand ihres Namens. Entspricht CreateSpecificCulture. |
| static [GetCultureInfo](./getcultureinfo/)(const String\&, const String\&) | Ermittelt die Kultur anhand ihres Namens. |
| static [GetCultureInfo](./getcultureinfo/)(int32_t) | Ermittelt die Kultur anhand ihrer ID. |
| static [GetCultureInfoByIetfLanguageTag](./getcultureinfobyietflanguagetag/)(const String\&) | Veraltet. Gibt ein schreibgeschütztes [CultureInfo](./)-Objekt anhand des angegebenen RFC‑4646-Sprachtags zurück. |
| static [GetCultures](./getcultures/)(CultureTypes) | Gibt Kulturen zurück, die in die angegebenen Typen fallen. |
| [GetFormat](./getformat/)(const TypeInfo\&) override | Gibt ein Formatobjekt für einen bestimmten Typ zurück. |
| [GetHashCode](./gethashcode/)() const override | Gibt den Hashcode des Objekts zurück. |
| [IsInherited](./isinherited/)() const | Liefert das is-inherited‑Flag. NUR FÜR INTERNEN GEBRAUCH. |
| [operator=](./operator=/)(const CultureInfo\&) |  |
| [operator==](./operator==/)(const CultureInfo\&) const | Vergleicht Kulturparameter. |
| static [ReadOnly](./readonly/)(const CultureInfoPtr\&) | Liefert eine schreibgeschützte Version der Kultur. |
| static [set_CurrentCulture](./set_currentculture/)(const CultureInfoPtr\&) | Setzt die Kultur für den aktuellen Thread. |
| static [set_CurrentUICulture](./set_currentuiculture/)(const CultureInfoPtr\&) | Setzt die UI‑Kultur des aktuellen Threads. |
| virtual [set_DateTimeFormat](./set_datetimeformat/)(DateTimeFormatInfoPtr) | Setzt Datumsformatinformationen. |
| static [set_DefaultThreadCurrentCulture](./set_defaultthreadcurrentculture/)(const CultureInfoPtr\&) | Setzt die Standardskultur in der aktuellen Anwendungsdomäne. |
| static [set_DefaultThreadCurrentUICulture](./set_defaultthreadcurrentuiculture/)(const CultureInfoPtr\&) | Setzt die Standard‑UI‑Kultur in der aktuellen Anwendungsdomäne. |
| virtual [set_NumberFormat](./set_numberformat/)(NumberFormatInfoPtr) | Ermittelt Informationen zum Zahlenformat. |
| [ToString](./tostring/)() const override | Konvertiert die Kultur in einen String. |
## Siehe auch

* Class [Object](../../system/object/)
* Class [IFormatProvider](../../system/iformatprovider/)
* Class [ICloneable](../../system/icloneable/)
* Namespace [System::Globalization](../)
* Library [Aspose.Font for C++](../../)
