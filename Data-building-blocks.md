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

Almost the same as **ontology**. Seems different from a **controlled vocabulary** - not sure.

## Ontology

The same as a **vocabulary** (a schema which defining classes/concepts and their recommended properties/predicates/relationships), but considered more advanced/complex/specific. There is plenty of overlap with the meaning of vocabulary.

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

## Controlled vocabulary
e.g. subject classifications for books, such as 'art', 'history', 'sport' etc.

A curated set of terms. Three main types of controlled vocabularies: **taxonomy**, **thesaurus**, **ontology**.

In Linked Data, each term is a URI. You can represent a controlled vocabulary using SKOS.

## Taxonomy

A curated set of classifications. Can be hierarchical, with a child having an implied relationship of "is-a" and "narrower"

## Thesaurus
e.g. AGROVOC, Eurovoc

A curated set of terms with a focus on joining similar ones. e.g. the same words in different languages.