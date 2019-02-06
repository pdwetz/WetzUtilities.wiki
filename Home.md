WetzUtilities is a small library of common utility and extension methods for .NET projects. The primary purpose is simply to improve quality-of-life for the developer.

It is opinionated. "Empty" checks refer to nulls (if nullable) as well as common defaults such as blank strings, zero, or MinDate. "ShortDate" ignores culture and is simply ISO 8601 date-only (partly because of the standard, but largely because it's simply the most useful since it ensures sort order and is easy to read as a human).

The origins of the various classes are from code I've carried around over the years from project to project, with slight variations/additions/removals in each. This library allows me to consolidate everything into a package I can share with  everyone.
