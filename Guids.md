## GuidExtensions
Extension methods for Guids, normal as well as nullable variations

### IsEmpty
Check if given Guid has no value or is Guid.Empty

### IsNotEmpty
Check if given Guid has a value and is not Guid.Empty

### GetNextGuid
Retrieve a sequential Guid to allow for ordering by the field. Primarily for cases where you need to store a Guid as primary key in a database and have it generated prior to making the database call.
