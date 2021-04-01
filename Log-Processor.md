# Text Processing
## Inner Read
Useful for getting text inside of characters.
```
innerRead(/,\)
//--- Input ---
a /quick brown\ fox
//--- Output ---
quick brown
```
### Special Cases
when looking for things inside parenthesis `( )` then do `innerRead(()` 

## Filter
Line by Line processor, looking for matches to a string.
```
filter(error)
//--- Input ---
x
xx
error: bad stuff
//--- Output ---
error: bad stuff
```
## Word Search
Looks for *words* matching a substring. *CASE Insensitive*
```
wordSearch(ID)
//--- Input ---
accId="1" polID
//--- Output ---
accId
polID
```

## Line Instance Count
Goes line by line counting the number of instances of given text then compares that to a given count, returns the line or the count of found text matching conditions.

```
LineInstanceCount( [ , 1 , > , count)
//--- input
Log[[[
line2[[
1
2
[[
//--- output
3
2
2
```
```
LineInstanceCount( [ , 1 , > , line)
//--- input
Log[[[
line2[[
1
2
[[
//--- output
Log[[[
line2[[
[[

```

# Extra Pass Nodes (Deprecated)
At this point, registers may be a better option.
```
extraPassNow()
//Runs extra pass for all processed "Extra Pass" nodes.
```
## plusBase
Adds original output and starts a new stream of processing

# Registers
These hold text and are addressable. The list starts at 0 and goes from there. Useful for keeping text from multiple log files.

```
// Register Number , Overwrite (T/F)
writeToRegister( 0, F)
// Register Number
readFromRegister(0)
```
read from register replaces current text with the registers text.

# File Processing
In general, you may want to load a directory, then process all files in that directory.

`DirectoryLoad` will load all files in a directory (one file per line).

if you further want to filter those files you can, but you must keep one file per line.

`loadFiles` will then begin processing files (saving the remaining instruction queue) and will load the first file in the list.

`nextFile` moves on to the next file in the queue, useful for collecting data from multiple log files.

`processFiles` saves the current output to the current file and moves to the next queue. Useful for bulk modification of files.
```
// Directory , load Sub Directories (T/F) , File Filter
DirectoryLoad(C:\Users\Administrator\Desktop\Scripts\testdirectory,T,*.md)
loadFiles()
// ... Do Something ...
//Don't save the file and load the next file:
nextFile()
//or
//Save the file and load the next file
processFiles()

```

# Conditions


