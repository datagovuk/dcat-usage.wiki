Things that:
* describe the structure of data - fields/classes/properties used
* define field/property properties
These things may well be common/reusable between releases of a dataset, or among datasets on the same subject.

ADMS [describes](http://www.w3.org/TR/vocab-adms/) "semantic assets", defined as highly reusable metadata (e.g. xml schemata, generic data models) and reference data (e.g. code lists, taxonomies, dictionaries, vocabularies). 
ADMS has a list of "assettypes": https://joinup.ec.europa.eu/svn/adms/ADMS_v1.00/ADMS_SKOS_v1.00.rdf

# Dataset-wide

## Schema
e.g. XSD, JSON schema, csvlint

Defines the structure of fields, and allowable values.

Almost the same as **vocabulary**

## Application Profile (of a vocabulary)
e.g. DCAT-AP

Describes the particular **vocabulary** **classes** and **properties** for a particular application. Less flexible, but helpful for aggregating/comparison.

## Vocabulary
e.g. Specific purpose: DCAT, VoID
General purpose: RDF Schema, Dublin Core, FOAF

Linked data terminology (mainly) which means a **schema** which defines **classes** (concepts) and their recommended **properties** (predicates/relationships). It often also comes with examples of use.

Almost the same as **ontology**. Seems different to a **controlled vocabulary** - not sure.

## Ontology
e.g. Music Ontology - describes live events, albums, artists etc using its own URIs and Dublin Core, FOAF etc

The same as a **vocabulary** (a schema which defining classes/concepts and their recommended properties/predicates/relationships), but considered more advanced/complex/specific/formal. There is plenty of overlap with the meaning of vocabulary.

You tend to use OWL to represent it (Web Ontology Language).

# Field-based

## Data Dictionary
e.g. http://www.hscic.gov.uk/hesdatadictionary

Each entry in a Data Dictionary defines a field. e.g. readable name of the field, code-name, length of value. A dataset schema would pick and choose fields from a data dictionary.

## Code list
e.g. Runway deposits http://codes.wmo.int/bufr4/codeflag/0-20-086

Defines discrete classifications.

## Classifications
e.g. ICD-10 https://isd.hscic.gov.uk/trud3/user/guest/group/0/pack/28

Defines discrete classifications and optionally the rules of how to correctly classify data points.

## Controlled vocabulary
e.g. subject classifications for books, such as 'art', 'history', 'sport' etc.

A curated set of terms, usually with defined relationships. Three main types of controlled vocabularies: **taxonomy**, **thesaurus**, **ontology**, differentiated by the types of relationships.

In Linked Data, each term is a URI. You can represent a controlled vocabulary using SKOS.

## Taxonomy
e.g. UNSPSC product hierarchy

A curated set of classifications (usually) with a hierarchical structure (usually). A child-parent relationship is denoted with the relationship of "is-a" and "broader"

Linked data uses SKOS to represent one.

## Thesaurus
e.g. AGROVOC, Eurovoc

A curated set of terms with a focus on joining similar ones. e.g. the same words in different languages. Or words that mean the same (or similar) e.g. Amazon knows that "pot" = "saucepan" so that you can search for either and get the same results.

Linked data uses SKOS to represent one.