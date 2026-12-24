---
title: "System::Xml::XmlSecureResolver Klasse"
linktitle: "XmlSecureResolver"
second_title: "Aspose.Font für C++"
description: "System::Xml::XmlSecureResolver Klasse. Hilft, eine andere Implementierung von XmlResolver zu sichern, indem das XmlResolver-Objekt umschlossen wird und die Ressourcen eingeschränkt werden, auf die das zugrunde liegende XmlResolver in C++ Zugriff hat."
type: docs
weight: 3600
url: /de/cpp/system.xml/xmlsecureresolver/
---
## XmlSecureResolver class


Hilft, eine andere Implementierung von [XmlResolver](../xmlresolver/) zu sichern, indem das [XmlResolver](../xmlresolver/)-Objekt umschlossen wird und die Ressourcen eingeschränkt werden, auf die das zugrunde liegende [XmlResolver](../xmlresolver/) Zugriff hat.

```cpp
class XmlSecureResolver : public System::Xml::XmlResolver
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [GetEntity](./getentity/)(SharedPtr\<Uri\>, String, const TypeInfo\&) override | Ordnet einen URI einem Objekt zu, das die eigentliche Ressource enthält. |
| [ResolveUri](./resolveuri/)(SharedPtr\<Uri\>, String) override | Löst die absolute URI aus der Basis- und relativen URIs, indem **ResolveUri** auf dem zugrunde liegenden [XmlResolver](../xmlresolver/) aufgerufen wird. |
| [set_Credentials](./set_credentials/)(SharedPtr\<Net::ICredentials\>) override | Legt die Anmeldeinformationen fest, die zur Authentifizierung von Webanfragen verwendet werden. |
| [XmlSecureResolver](./xmlsecureresolver/)(const SharedPtr\<XmlResolver\>\&, const String\&) | Initialisiert eine neue Instanz der [XmlSecureResolver](./)-Klasse mit dem bereitgestellten [XmlResolver](../xmlresolver/) und der URL. |
## Typedefs

| Typedef | Beschreibung |
| --- | --- |
| [Ptr](./ptr/) | Ein Alias für einen Shared‑Pointer auf eine Instanz dieser Klasse. |
## Hinweise



Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../../system/makeobject/) zugewiesen werden. Erstellen Sie niemals Instanzen dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertionsfehlern führt. Wickeln Sie diese Klasse stets in einen [System::SmartPtr](../../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben.

## Siehe auch

* Class [XmlResolver](../xmlresolver/)
* Namespace [System::Xml](../)
* Library [Aspose.Font for C++](../../)
