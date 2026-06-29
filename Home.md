# MarcusMedina.Fluent.Data

Fluent extension methods for CSV, JSON and XML — format conversion directly on `string`, `object` and collections.

```bash
dotnet add package MarcusMedina.Fluent.Data
```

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

// XML
"<tag>".ToXmlContent();                // "&lt;tag&gt;"
```

## Links
- [NuGet.org](https://www.nuget.org/packages/MarcusMedina.Fluent.Data/)
- [GitHub](https://github.com/MarcusMedinaPro/MarcusMedina.Fluent.Data)
