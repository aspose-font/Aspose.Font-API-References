---
title: "System::Buffers namnrymd"
linktitle: "System::Buffers"
second_title: "Aspose.Font för C++"
description: "Hur man använder System::Buffers namnrymd i C++."
type: docs
weight: 2800
url: /sv/cpp/system.buffers/
---



## Klasser

| Klass | Beskrivning |
| --- | --- |
| [ArrayBufferWriter](./arraybufferwriter/) | Representerar en heap‑baserad, array‑baserad utmatningssink som data kan skrivas till. |
| [ArrayPool](./arraypool/) | Tillhandahåller en trådsäker pool för återanvändning av hanterade array‑instanser ([ArrayPtr<T>](../system/arrayptr/)). |
| [BuffersExtensions](./buffersextensions/) | Tillhandahåller hjälpfunktioner i extensions‑stil för att arbeta med buffertar. |
| [IBufferWriter](./ibufferwriter/) | Representerar en mottagare för data, i vilken en konsument kan skriva data. Objekt av denna klass bör endast allokeras med hjälp av funktionen [System::MakeObject()](../system/makeobject/). Skapa aldrig en instans av denna typ på stacken eller med operatorn new, eftersom det kommer att leda till körfel och/eller påståendefel. Omslut alltid denna klass i en [System::SmartPtr](../system/smartptr/) pekare och använd denna pekare för att skicka den till funktioner som argument. |
| [MemoryHandle](./memoryhandle/) | Representerar ett handtag till ett minnesblock. |
| [MemoryManager](./memorymanager/) | Tillhandahåller en abstraktion för hantering av minnesblock. |
| [ReadOnlySequence](./readonlysequence/) | Representerar en sekvens av element som kan stödjas antingen av ett enda sammanhängande minnesblock eller av en länkad lista med sammanhängande minnessegment. |
| [ReadOnlySequenceSegment](./readonlysequencesegment/) | Representerar en nod i en länkad lista som innehåller ett enda sammanhängande minnessegment som deltar i en flersegmentig [ReadOnlySequence<T>](./readonlysequence/). |
| [SearchValues](./searchvalues/) | Tillhandahåller en oföränderlig, skrivskyddad uppsättning värden optimerad för effektiv sökning. Värden lagras i en hash‑uppsättning, så [Contains()](./searchvalues/contains/) utför en genomsnittlig O(1)-uppslagning. |
| [StandardFormat](./standardformat/) | Representerar en standardformat‑specifierare med en valfri precision. Den omsluter en format‑symbol (ett enda tecken, t.ex. 'D', 'X', 'O' eller '\0' för standardformatet) och en valfri precision i intervallet [0, 99]. Denna typ bör allokeras på stacken och skickas till funktioner som värde eller referens. Använd aldrig klassen [System::SmartPtr](../system/smartptr/) för att hantera objekt av denna typ. |
## Enums

| Enum | Beskrivning |
| --- | --- |
| [OperationStatus](./operationstatus/) | Representerar statusen för en operation som bearbetar en buffert. |
