# API Reference

Namespace: `MarcusMedina.Fluent.Data.Extensions`

## CSV — on `string`

| Method | Description |
|--------|-------------|
| `ToCsvField()` | Escapes value for use in a CSV line |
| `FromCsvField()` | Unescapes a CSV field |
| `SplitCsvLine()` | Splits a CSV line respecting quoted fields |
| `ToCsvLine(separator)` | Joins parts into a CSV line |

## CSV — on collections

| Method | Description |
|--------|-------------|
| `ToCsv()` | `IEnumerable<string>` → CSV text |
| `ToCsv()` | `string[]` → CSV text |
| `FromCsvToList()` | CSV text → `List<string>` |
| `FromCsvToArray()` | CSV text → `string[]` |

## JSON — on `string`

| Method | Description |
|--------|-------------|
| `ToJsonString()` | Escapes string for embedding in JSON |
| `FromJsonString()` | Unescapes a JSON string |
| `IsValidJson()` | Returns true if valid JSON |

## JSON — on `object` and collections

| Method | Description |
|--------|-------------|
| `ToJsonArray()` | Serializes to a JSON array string |
| `FromJsonToList<T>()` | JSON array → `List<T>` |
| `FromJsonToArray<T>()` | JSON array → `T[]` |

## XML — on `string`

| Method | Description |
|--------|-------------|
| `ToXmlContent()` | HTML-encodes for XML text content |
| `FromXmlContent()` | Decodes XML-encoded content |

## Base64 — on `string`

| Method | Description |
|--------|-------------|
| `ToBase64()` | Encodes to Base64 |
| `FromBase64()` | Decodes from Base64 |
| `IsValidBase64()` | Validates Base64 string |

## URL — on `string`

| Method | Description |
|--------|-------------|
| `ToUrlEncoded()` | URL-encodes the string |
| `FromUrlEncoded()` | URL-decodes the string |
