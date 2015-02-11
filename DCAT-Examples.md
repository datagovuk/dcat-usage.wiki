Here are some example snippets of DCAT showing useful patterns. We intend to discuss and iterate these, so they become example of best practice, although at the start they may not be very good! So please raise [issues](https://github.com/datagovuk/dcat-usage/issues) to question and suggest improvements.

## Links to data

### Download URL

This is the simplest case - the data is in a file that you can GET at the URL.
```
   :dataset-001-csv
       a dcat:Distribution ;
       dcat:downloadURL <http://www.example.org/files/001.csv> ;
       .
```
(from http://www.w3.org/TR/vocab-dcat/#example )

Example:
* http://data.highways.gov.uk/ha-roadworks/ha-roadworks_2013_07_29.xml
* Roadworks planned for week commencing 29th July 2013 (UK)
* This data was published as an easily downloadable file. It will not change.

### Landing page
```
   :dataset-002 
       a dcat:Dataset ;
       dcat:landingPage <http://example.org/dataset-002.html> ;
       .
```
http://www.w3.org/TR/vocab-dcat/#example-landing-page

i.e. the landing page is a property of the Dataset - it is not a Distribution.

A landing page provides in-direct access to the data. There are several reasons publishers tend to use a landing page - here they are discussed:

* It provides metadata and context (such as limitations and caveats) for the data. This can be very important for not misinterpreting data. UK has law that ensures the Office for National Statistics always provides this metadata with the data. I think this information should be put into the catalogue record (e.g. description field) or in a document that the catalogue record links to.

* When there are lots of data links, it can be convenient when inputting metadata into a catalogue to only provide the one link to the landing page. I think data providers to publish their metadata in machine readable format, such as DCAT via RDFA or API, so that all the direct data links make it into the centralized catalogue.

* It is a central 'home' page for the dataset, going beyond data/metadata, such as a place to discuss the data. I think that if publishers can commit the resources to managing this 'home' for the data then this is a positive. If it is just data and metadata then it may be better for them to simply use the central portal as the 'official home' for the data, where hopefully there is facility for discussion and feedback.

* Ask the user questions. This might be to choose the format to receive it in, or which slice of the data is wanted. This can be helpful when datasets are large, such as each month of police.uk's data is 1 GB, so offering a service to provide smaller geographical chunks is useful to users. Or 

So whilst landing pages have their place, it is MORE important that the links to the data themselves are catalogued. When a direct link to data is provided, it makes it machine-accessible in bulk, allowing for automatic and bulk operations, such as providing cache of the data, putting it in a datastore to provide basic API access, analysis of the data across a datastore, detecting updates etc.

Example HSCIC:
* http://www.hscic.gov.uk/searchcatalogue?productid=15165
* Landing page provides in-direct access to the data. Ideally the download URL (i.e. to the XLSX file) are catalogued as well as this download page. 

Example police.uk:
* http://data.police.uk/data/
* Landing page is a form for slicing the data by place and date, with the option to include outcomes. It is worth noting that it helpfully also provides direct access to the data in bulk here: http://data.police.uk/data/archive/

Example Met Office:
* http://data.gov.uk/metoffice-data-archive
* Landing page is a form to get a slice for a particular dataset, place and date/time. There doesn't appear to be a bulk download option.

Example Bona Vacantia:
* https://www.gov.uk/government/statistical-data-sets/unclaimed-estates-list
* Landing page contains a link to data. The URL to the data is contained in that web page and the URL changes daily with the updated data.

### APIs

How to express a custom API e.g. SPARQL endpoint. DCAT spec suggests using "dcat:accessURL". 
```
   :dataset-1 
       a dcat:Distribution ;
       dcat:accessURL <http://example.org/geopedia/sparql> ;
       dcat:mediaType "application/sparql-query" ;
       .
```
However it's also been suggested to use VoID:
```
   :dataset-1 
       a dcat:Dataset ;
       void:sparqlEndpoint <http://opendatacommunities.org/sparql" ;
       .
```
 (from [OpenDataCommunities](http://opendatacommunities.org/data/administrative-geography.rdf))
 or even PROV: https://code.google.com/p/void-impl/issues/detail?id=110
```
dcat:distribution [
         a sd:NamedGraph;
         sd:name <http://dbpedia.org/> ;
         prov:atLocation <http://example.org/geopedia/sparql>;   # Where, the understanding is that there is some [ a sd:Service; sd:endpoint <http://example.org/geopedia/sparql> ]
  ];
```
Or have I misinterpreted that last one?

### Slices of the dataset

Where the dataset has been sliced by time or location, how to express that in DCAT?

ODC suggests http://purl.org/dc/terms/spatial

### Multiformat data

It is reasonably common to publish a dataset in several different formats. e.g. a list of council buildings in both XML and CSV format. Or spend transaction data in CSV and PDF.

Can DCAT express "this is the same data, but in a different format"? (i.e. as opposed to two different slices of the dataset)

Example: Defra geodata
* available equally as ESRI Shapefile, MapInfo TAB or GML
* http://www.geostore.com/environment-agency/WebStore?xml=environment-agency/xml/ogcDataDownload.xml

### Data updates in-place

Can we express that the data behind the URL changes? It would be useful knowledge that it shouldn't be cached or put in a datastore, for example.

e.g. Real-time data API for bus arrivals at bus stops (London), described here: https://www.tfl.gov.uk/cdn/static/cms/documents/tfl-live-bus-and-river-bus-arrivals-api-documentation.pdf

e.g. New data is appended every day: http://data.carbonculture.net/orgs/cabinet-office/70-whitehall/reports/elec00.csv

e.g. New data is appended every month: http://data.gov.uk/dataset/provisional-monthly-hospital-episode-statistics-for-admitted-patient-care-outpatient-and-accident

e.g. New data is appended every year: http://www.ons.gov.uk/ons/rel/vsob2/civil-partnership-statistics--united-kingdom/2013/rtd-formations.xls

### Doesn't update

e.g. Borehole data, collected in 1970's and remains accurate enough not to update: http://data.gov.uk/dataset/coal-authority-borehole-log-data

e.g. River basin catchment areas: http://data.gov.uk/dataset/afbi-primary-river-basin-catchments-ni-inspire-view-service