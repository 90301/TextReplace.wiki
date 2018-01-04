### Summary
Used with: SQL

The Sql Flat File command uses a csv input with a few variables to create a fixed width file in SQL.

### Variable Defines
var - the text to replace

sql_string_var - the text to replace in quotes

tables - the database tables the variables are being pulled from (What is put in the "From" clause)

order - what to order by (simply what is put in the "Order By" clause)

SqlColumn , Flat File Length , OPTIONAL Processor Instructions... - The variables

### Processor Instructions
remove() - This removes whatever text is in the parenthesis (commas / dashes / you name it) 

pad('') - pads with this character instead of the default space.

leftpad - pads from the left (instead of the default right pad)
### Example

```
/*
sql flatfile blockstart
var csvVar
tables dbo.sgt_employer_rfa_extract_data
order EMPLOYER_ACCOUNT_ID
ssn,9,leftPad
wages_amt,15,remove(.),pad('0'),leftPad
CCYYQ_ID,5
first_name,50
last_name,50
fein,9
entity_name,100,remove(,)
address_1,100
address_2,60
city,40
state_code_value,2
zip,10,remove(-)
sql flatfile blockend
*/
```