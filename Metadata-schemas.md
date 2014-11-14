Here are details about metadata schemas in real use:

USA
* data.gov harvests its catalog from agencies in "data.json" format which has a core fields that are DCAT represented in JSON, but with the predicate namespaces dropped (i.e. "license" instead of "dct:license"). In addition they have 6 custome fields (e.g. accessLevel, accessLevelComment, systemOfRecords, bureauCode, programCode & dataQuality). Full docs here: http://project-open-data.github.io/schema/
* records made available in DCAT e.g. http://catalog.data.gov/dataset/consumer-complaint-database.rdf

Australia
* internal format is CKAN fields plus a extra fields - geo spatial coverage, temporal coverage, language, update freq, AGIFT function/theme, jurisdiction - documentation here: https://toolkit.data.gov.au/index.php?title=How_to_use_data.gov.au#Manual_Publishing
* records made available in DCAT e.g. http://data.gov.au/dataset/6b992102-1163-46dc-bbe0-bb997d2ffdb4.rdf

OGP G8 metadata mapping - https://github.com/project-open-data/G8_Metadata_Mapping

Aragon (Spain)
* Using EU's DCAT-AP examples: http://opendata.aragon.es/public/documentos/Technical_Guide_v1.02_en.pdf