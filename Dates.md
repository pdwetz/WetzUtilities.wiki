## DateTime and DateTimeOffset
Methods in both classes mirror each other and cover both normal and nullable types when appropriate.

### IsEmpty
Shorthand for whether nullable types have a value, and all types are not MinValue

### IsNotEmpty
Shorthand for whether nullable types don't have a value, or any type is MinValue

### SafeYear
If IsEmpty(), returns null. Otherwise year.

### SafeShortDate
If IsEmpty(), returns null. Otherwise ISO 8601 formatted date.
