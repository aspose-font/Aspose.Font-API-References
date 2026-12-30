---
title: "Aspose::Font::CffDataProviders::CffUpdateStringIndexStrategy enum"
linktitle: "CffUpdateStringIndexStrategy"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::CffDataProviders::CffUpdateStringIndexStrategy enum. Anger hur man lägger till strängar i CFF String INDEX-lagringen. När vi försöker lägga till en sträng i CFF String INDEX kan det uppstå en situation där denna sträng redan finns i String INDEX. Genom att använda alternativet SearchForDuplicates kan vi tvinga en sökning i String INDEX för att upptäcka om strängen redan finns eller inte. Detta tillvägagångssätt sparar utrymme i String INDEX-strukturen, men kräver mer tid för att lägga till strängen i C++."
type: docs
weight: 1000
url: /sv/cpp/aspose.font.cffdataproviders/cffupdatestringindexstrategy/
---
## CffUpdateStringIndexStrategy enum


Specificerar hur man lägger till strängar i CFF String INDEX‑lagring. När vi försöker lägga till en sträng i CFF String INDEX kan det uppstå en situation där strängen redan finns i String INDEX. Genom att använda alternativet [SearchForDuplicates](../) kan vi tvinga en sökning i String INDEX för att upptäcka om strängen redan finns eller inte. Detta tillvägagångssätt sparar utrymme i String INDEX‑strukturen, men kräver mer tid för att lägga till strängen.

```cpp
enum class CffUpdateStringIndexStrategy
```

### Värden

| Namn | Värde | Beskrivning |
| --- | --- | --- |
| SearchForDuplicates | 0 | Anger att sökningen efter strängen som ska läggas till ska utföras i String INDEX-strukturen för att undvika att lägga till dubbletter. |
| AddStringAsIs | 1 | Anger att inga kontroller för dubbletter ska utföras när en sträng läggs till. Detta tillvägagångssätt är snabbare, men kan leda till ineffektiv minnesanvändning för String INDEX. |

## Se även

* Namespace [Aspose::Font::CffDataProviders](../)
* Library [Aspose.Font for C++](../../)
