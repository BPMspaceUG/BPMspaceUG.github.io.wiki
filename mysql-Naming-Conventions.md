# general
* Try to limit the name to 50 characters (shorter is better)
Avoid using underscores even if the system allows it, except where noted in this document. CamelCase (also camel caps,  medial capitals or PascalCase notation achieves the same word separation without them and in fewer characters.
* Use only letters or underscores (try to avoid numbers)
* Use a letter as the first character of the name. (don't start names with underscores or numbers) 
* Limit the use of abbreviations (can lead to misinterpretation of names) 
* Limit the use of acronyms (some acronyms have more than one meaning e.g. "ASP") 
* Make the name readable (they shouldn't sound funny when read aloud).
* Avoid using spaces in names even if the system allows it.

## tables
* Table names should be singular
* Don’t use prefixes and abbreviations in Table names
* use CamelCase in Table names
* For table names, underscores should not be used
* n:m tables (Junction/Intersection Tables) should be named by concatenating the names of the tables
   
## columns
* the columns name of the Primary Key Fields should simply be [TableName]_id
* the columns name of the Foreign Key Fields should have the exact same name as they do in the parent table
* don't use the [TableName] in the columns name except in the Primary Key Fields
* do not prefix your columns name with eg. "fld_" or "Col_"
* Bit fields should be given affirmative boolean names like "deprecated"

## views
* view names should start with "v_" - While it is pointless to prefix tables, it can be helpful for views. 
* view names should be should be different depending on the type or purpose of the view
** views with no join shall have the name of the tabel v_[TableName]
** views with one or more joins shall have the name of all tabel e.g. v_[TableName][TableName][TableName]
** views with a WHERE statement and/or a selection criteria can have a suffix to specifie the purpose e.g. v_[TableName][TableName]_only_ID or v_[TableName]_deprecated_true


