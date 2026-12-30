---
title: "System::Buffers Namespace"
linktitle: "System::Buffers"
second_title: "Aspose.Font für C++"
description: "Wie man den System::Buffers Namespace in C++ verwendet."
type: docs
weight: 2800
url: /de/cpp/system.buffers/
---



## Klassen

| Klasse | Beschreibung |
| --- | --- |
| [ArrayBufferWriter](./arraybufferwriter/) | Stellt ein heap‑basiertes, array‑basiertes Ausgabesink dar, in das Daten geschrieben werden können. |
| [ArrayPool](./arraypool/) | Stellt einen thread‑sicheren Pool zum Wiederverwenden verwalteter Array‑Instanzen bereit ([ArrayPtr<T>](../system/arrayptr/)). |
| [BuffersExtensions](./buffersextensions/) | Stellt erweiterungsartige Hilfsmethoden für die Arbeit mit Puffern bereit. |
| [IBufferWriter](./ibufferwriter/) | Stellt ein Datensink dar, in das ein Verbraucher Daten schreiben kann. Objekte dieser Klasse sollten nur über die Funktion [System::MakeObject()](../system/makeobject/) alloziert werden. Erstellen Sie niemals eine Instanz dieses Typs auf dem Stack oder mit dem Operator new, da dies zu Laufzeitfehlern und/oder Assertion-Fehlern führt. Wickeln Sie diese Klasse immer in einen [System::SmartPtr](../system/smartptr/) Zeiger und verwenden Sie diesen Zeiger, um ihn als Argument an Funktionen zu übergeben. |
| [MemoryHandle](./memoryhandle/) | Stellt einen Handle zu einem Speicherblock dar. |
| [MemoryManager](./memorymanager/) | Stellt eine Abstraktion zur Verwaltung von Speicherblöcken bereit. |
| [ReadOnlySequence](./readonlysequence/) | Stellt eine Sequenz von Elementen dar, die entweder durch einen einzelnen zusammenhängenden Speicherblock oder durch eine verkettete Liste zusammenhängender Speichersegmente unterstützt werden kann. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/) | Stellt einen verketteten Listenknoten dar, der ein einzelnes zusammenhängendes Speichersegment enthält, das an einer mehrsegmentigen [ReadOnlySequence<T>](./readonlysequence/) teilnimmt. |
| [SearchValues](./searchvalues/) | Stellt ein unveränderliches, schreibgeschütztes Wertepaar bereit, das für effizientes Suchen optimiert ist. Werte werden in einer Hash‑Menge gespeichert, sodass [Contains()](./searchvalues/contains/) eine durchschnittliche O(1)-Suche ausführt. |
| [StandardFormat](./standardformat/) | Stellt einen Standard-Formatbezeichner mit optionaler Präzision dar. Er kapselt ein Formatsymbol (ein einzelnes Zeichen, z. B. 'D', 'X', 'O' oder '\0' für das Standardformat) und eine optionale Präzision im Bereich [0, 99]. Dieser Typ sollte auf dem Stack alloziert und Funktionen per Wert oder Referenz übergeben werden. Verwenden Sie niemals die Klasse [System::SmartPtr](../system/smartptr/) zur Verwaltung von Objekten dieses Typs. |
## Enums

| Aufzählung | Beschreibung |
| --- | --- |
| [OperationStatus](./operationstatus/) | Stellt den Status einer Operation dar, die einen Puffer verarbeitet. |
