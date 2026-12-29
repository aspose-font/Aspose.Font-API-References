---
title: "System::Runtime::Serialization Namensraum"
linktitle: "System::Runtime::Serialization"
second_title: "Aspose.Font für C++"
description: "So verwenden Sie den System::Runtime::Serialization Namensraum in C++."
type: docs
weight: 6200
url: /de/cpp/system.runtime.serialization/
---



## Klassen

| Klasse | Beschreibung |
| --- | --- |
| [FormatterConverter](./formatterconverter/) | Stellt eine Basisimplementierung des [System::Runtime::Serialization::IFormatterConverter](./iformatterconverter/) Interfaces dar. |
| [IFormatterConverter](./iformatterconverter/) | Stellt die Verbindung zwischen einer Instanz von [System::Runtime::Serialization::SerializationInfo](./serializationinfo/) und der vom Formatter bereitgestellten Klasse bereit, die am besten geeignet ist, die Daten innerhalb von [System::Runtime::Serialization::SerializationInfo](./serializationinfo/) zu analysieren. |
| [ISerializable](./iserializable/) | Schnittstelle eines Objekts, das serialisierbar ist. Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [SerializationInfo](./serializationinfo/) | Enthält eine Menge benannter Felder, die ein serialisiertes Objekt darstellen. Nicht implementiert. Objekte dieser Klasse sollten nur mit der Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger ein und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [StreamingContext](./streamingcontext/) | Dummy-Klasse, um von StreamingContext abhängige übersetzte Klassen kompilierbar zu machen. Verwalten Sie keine Instanzen dieser Klasse mit [SmartPtr](../system/smartptr/), sie müssen ausschließlich auf dem Stack zugewiesen werden. |
