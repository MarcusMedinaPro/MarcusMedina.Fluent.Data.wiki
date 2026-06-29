# Getting Started

## Install

```bash
dotnet add package MarcusMedina.Fluent.Data
```

Requires .NET 10+

## Import

```csharp
using MarcusMedina.Fluent.Data.Extensions;
```

## CSV

```csharp
// Escape a value for use inside a CSV line
"hello, world".ToCsvField();       // "\"hello, world\""
"normal".ToCsvField();             // "normal"

// Split a CSV line respecting quoted fields
"a,b,\"c,d\",e".SplitCsvLine();   // ["a", "b", "c,d", "e"]

// Serialize a collection to CSV
var names = new List<string> { "Anna", "Bob" };
names.ToCsv();  // "Anna\r\nBob\r\n"
```

## JSON

```csharp
// Escape string for embedding in JSON
"say \"hello\"".ToJsonString();    // "say \\\"hello\\\""

// Validate
"{}".IsValidJson();                // true
"not json".IsValidJson();          // false

// Serialize object to JSON array
var items = new[] { "a", "b" };
items.ToJsonArray();               // "[\"a\",\"b\"]"
```

## XML

```csharp
"<b>bold</b>".ToXmlContent();     // "&lt;b&gt;bold&lt;/b&gt;"
"&lt;tag&gt;".FromXmlContent();   // "<tag>"
```
