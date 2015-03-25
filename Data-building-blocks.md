Things that:
* describe the structure of data - fields/classes/properties used
* define field/property properties
* common between releases of a dataset, or among datasets on the same subject

# Dataset-wide

## Schema
e.g. XSD, JSON schema, csvlint
Defines the structure of fields, and allowable values.

Almost the same as **terms**

## Application Profile
e.g. DCAT-AP

Describes the particular **vocabulary** **classes** and **properties** for a particular application.

## Vocabulary
e.g. Specific purpose: DCAT, VoID
General purpose: RDF Schema, Dublin Core, FOAF

Linked data term (mainly) which means a **schema** which defining **classes** (concepts) and their recommended **properties** (predicates/relationships). It often also comes with examples of use.

Almost the same as **ontology**

## Ontology

Term is used when a vocabulary is more advanced/complex vocabulary. Not clearly different.

# Field-based

## Data Dictionary
e.g. http://www.hscic.gov.uk/hesdatadictionary

Each entry in a Data Dictionary defines a field. e.g. readable name of the field, code-name, length of value.

## Code list
e.g. Runway deposits http://codes.wmo.int/bufr4/codeflag/0-20-086

Defines discrete classifications.

## Classifications
e.g. ICD-10 https://isd.hscic.gov.uk/trud3/user/guest/group/0/pack/28

Defines discrete classifications and optionally the rules of how to correctly classify data points.