


### New Predicates

The following predicates were necessary to be created in order to preserve the provenance as well as the data source information.

predicate	DataType	Column

| predicate        | DataType           | Dataset Column  |
| ------------- |:-------------:| -----:|
| http://purl.org/dc/elements/1.1/source  | http://www.w3.org/ns/r2rml#Literal | Quellen |
| hp:childComment      | http://www.w3.org/ns/r2rml#Literal     |   Kinder |
| hp:registryFolder | http://www.w3.org/ns/r2rml#Literal      |    Karteikasten |
| hp:registryCollection | http://www.w3.org/ns/r2rml#Literal      |    Erfassungs-Nr |
| hp:registrySort | http://www.w3.org/ns/r2rml#Literal      |    Sort-Nr |
| foaf:title | http://www.w3.org/ns/r2rml#Literal      |    Präfix |

http://purl.org/dc/elements/1.1/source	http://www.w3.org/ns/r2rml#Literal	Quellen

hp:childComment http://www.w3.org/ns/r2rml#Literal	Kinder

hp:registryFolder http://www.w3.org/ns/r2rml#Literal Karteikasten

hp:registryCollection http://www.w3.org/ns/r2rml#Literal http://www.w3.org/ns/r2rml#Literal Erfassungs-Nr

hp:registrySort http://www.w3.org/ns/r2rml#Literal Sort-Nr

foaf:title      http://www.w3.org/ns/r2rml#Literal Präfix

### Bugs in SPARQLMAP tool

The following issues were reported during the dataset conversion.

https://github.com/tomatophantastico/sparqlmap/issues/15
https://github.com/tomatophantastico/sparqlmap/issues/14
https://github.com/tomatophantastico/sparqlmap/issues/13
https://github.com/tomatophantastico/sparqlmap/issues/12
https://github.com/tomatophantastico/sparqlmap/issues/11