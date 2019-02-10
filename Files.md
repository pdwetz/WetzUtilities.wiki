## FileUtilities
Helper methods for simple file access scenarios. For large files, don't use these read/write methods and use logic with a buffer instead.

### SetupDirectory
Creates directory if it doesn't already exist

### LoadTextFile and LoadTextFileAsync
Load text file from given path.

### WriteTextFile and WriteTextFileAsync
Write text file to given path. Will attempt to create directory if it doesn't exist.

### GetNextName
Returns next iterative name for given file and path. Useful to avoid accidentally overwriting a file when copying/moving/renaming. As an example, if f:\temp\sample.txt exists, it will return f:\temp\sample-1.txt

### SafeMoveFile
Move the given file to target folder, creating folder if necessary and renaming file if the name already exists in target location.

### SafeCopyFile
Copy the given file to target folder, creating folder if necessary and renaming file if the name already exists in target location.

### SafeRenameFile
Rename the given file, iterating to avoid overwriting existing files with preferred name.