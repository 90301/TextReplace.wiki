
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
## Plus Base and Extra Pass Now
```
plusBase()
// Adds original output and starts a new stream of processing
extraPassNow()
//Runs extra pass for all processed "Extra Pass" nodes.
```
