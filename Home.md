# MarcusMedina.Fluent.Data

Fluent extension methods for CSV, JSON and XML — format conversion directly on `string`, `object` and collections.

```bash
dotnet add package MarcusMedina.Fluent.Data
```

## Why this exists

> This started as a C++ tool built for a tenant association — reading laundry-room access-tag logs to work out who kept stealing other residents' booked slots. Years later it turned into a fun assignment for my students: read the logs, identify whose tag was used, work out who went in and out and how long they stayed — extended so we could also track people entering and leaving the building itself. It's stuck with me ever since as a reminder never to get sloppy with CSV/JSON when importing real-world data.
>
> In this case, I wanted a fluent layer solid enough that I'd trust it with real log data again, not just toy examples.

## Who this is for

- **New to C#?** A gentle way to see fluent extension methods in action on data you already understand (CSV/JSON strings) — no framework to install, just `using` and go.
- **Professional?** A lightweight format-conversion layer for log parsing, import/export scripts, and small ETL jobs where pulling in a full data-processing framework would be overkill.

## Pages
- [[Getting Started]]
- [[API Reference]]

## Quick Example

```csharp
using MarcusMedina.Fluent.Data.Extensions;

// CSV
"hello, world".ToCsvField();           // "\"hello, world\""
"a,b,\"c,d\"".SplitCsvLine();          // ["a", "b", "c,d"]

// JSON
"{\"name\":\"Anna\"}".IsValidJson();   // true
"say \"hi\"".ToJsonString();           // "say \\\"hi\\\""
new { Name = "Anna" }.ToJson();        // "{\"name\":\"Anna\"}"

// XML
"<tag>".ToXmlContent();                // "&lt;tag&gt;"
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Fluent.Data/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.Fluent.Data)
