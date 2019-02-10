## StringExtensions

### IsEmpty
Check if given string is IsNullOrWhiteSpace

### IsNotEmpty
Check if given string is not IsNullOrWhiteSpace

### IsUnorderedSubstring
Check if source is a substring or not. Actual order of characters is ignored (e.g. "abc" would be valid substring of "decba")

### SafeEquals
Allows chaining equality method regardless of whether source is null or not

### SafeHashCode
Allows chaining hash method regardless of whether source is null or not

### Shave
Shortens any string over a set amount, appending a string (defaulting to "..." if it does so)

### ParsePrefix
Parse prefix within phrase, re-ordering result so that it is comma separated with prefix trailing. E.g. "The Phrase", "The " => "Phrase, The"

### TryParseDate/Offset
Helper method for parsing a date string into a nullable DateTime. If invalid, empty, etc., result will be null.

### ParseTimeSpan
Parses given string into a TimeSpan. Empty strings result in new TimeSpan.

### Contains
Case-insensitive override for contains

### URLFriendly
Produces optional, URL-friendly version of a title. E.g. "A Title" => "a-title".

### RemapInternationalCharToAscii
Helper method for converting various international characters to simple ASCII equivalents.
