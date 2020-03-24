note: `title` is provided by `Hyrax::WorkBehavior`

## local properties

name                   | required? | multiple? | controlled? | predicate (uri)
-----------------------|-----------|-----------|-------------|----------------
title                  | yes       | no        | no          | `http://purl.org/dc/terms/title`
subtitle               | no        | yes       | no          | `http://purl.org/spar/doco/Subtitle`
title_alternative      | no        | yes       | no          | `http://purl.org/dc/terms/alternative`
publisher              | no        | yes       | no          | `http://purl.org/dc/elements/1.1/publisher`
source                 | no        | yes       | no          | `http://purl.org/dc/terms/source`
resource_type          | yes       | yes       | yes (local) | `http://purl.org/dc/terms/type`
physical_medium        | no        | yes       | no          | `http://purl.org/dc/terms/PhysicalMedium`
language               | no        | yes       | yes (local-ish) | `http://purl.org/dc/elements/1.1/language`
abstract               | no        | yes       | no          | `http://purl.org/dc/terms/abstract`
description            | no        | yes       | no          | `http://purl.org/dc/elements/1.1/description`
note                   | no        | yes       | no          | `http://www.w3.org/2004/02/skos/core#note`
identifier             | no        | yes       | no          | `http://purl.org/dc/terms/identifier`
bibliographic_citation | no        | yes       | no          | `http://purl.org/dc/terms/bibliographicCitation`
date_issued            | no        | yes       | no          | `http://purl.org/dc/terms/issued`
date_available         | no        | yes       | no          | `http://purl.org/dc/terms/available`
creator                | no        | yes       | no          | `http://purl.org/dc/elements/1.1/creator`
contributor            | no        | yes       | no          | `http://purl.org/dc/elements/1.1/contributor`
editor                 | no        | yes       | no          | `http://purl.org/ontology/bibo/editor`
academic_department    | no        | yes       | yes (local) | `http://vivoweb.org/ontology/core#AcademicDepartment`
division               | no        | yes       | yes (local) | `http://vivoweb.org/ontology/core#Division`
organization           | no        | yes       | yes (local) | `http://vivoweb.org/ontology/core#Organization`
related_resource       | no        | yes       | no          | `http://www.w3.org/2000/01/rdf-schema#seeAlso`
subject                | no        | yes       | yes (FAST)  | `http://purl.org/dc/elements/1.1/subject`
keyword                | no        | yes       | no          | `http://schema.org/keywords`
location               | no        | yes       | yes (geonames) | `http://purl.org/dc/terms/spatial`
license                | no        | no        | no          | `http://purl.org/dc/terms/license`
rights_statement       | yes       | no        | yes         | `http://www.europeana.eu/schemas/edm/rights`
rights_holder          | no        | yes       | no          | `http://purl.org/dc/terms/rightsHolder`