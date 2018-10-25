Currently, we only support ingestion via zipped [BagIt]-compliant directories, one per item. The `data/` directories are expected to include:

  - a `metadata.csv` file with `"key"` and `"value"` headers (see [below](#metadata-template))
  - all files expected to be attached to the work.

> **Note:** any `license.txt` files are explicitly skipped; the access rights are expected to be defined in the metadata.

The rake task `spot:ingest` requires passing two arguments: a [source](sources), and the path to either a zipped bag or a directory of zipped bags.

Examples:

    # ingesting a single LDR bag
    bundle exec rails spot:ingest[ldr,/path/to/bag.zip]

    # ingesting a directory of Magazine bags
    bundle exec rails spot:ingest[magazine,/path/to/magazine-bags]

> **Note:** This task enqueues jobs, so if your Sidekiq server is not up, nothing will be ingested


## sources

A "source" defines the origin of the object. This is a shorthand key to determine which metadata mapper to use. 
Available options are:

source key    | description                  | class
--------------|------------------------------|--------------------
`ldr`         | Lafayette Digital Repository | [Spot::Mappers::LdrDspaceMapper]
`magazine`    | Lafayette Magazine archive   | [Spot::Mappers::MagazineMapper]
`newspaper`   | Lafayette newspaper archive  | [Spot::Mappers::NewspaperMapper]
`shakespeare` | Shakespeare Bulletin archive | [Spot::Mappers::ShakespeareBulletinMapper]

[Spot::Mappers::LdrDspaceMapper]: /LafayetteCollegeLibraries/spot/tree/master/app/services/spot/mappers/ldr_dspace_mapper.rb
[Spot::Mappers::MagazineMapper]: /LafayetteCollegeLibraries/spot/tree/master/app/services/spot/mappers/magazine_mapper.rb
[Spot::Mappers::NewspaperMapper]: /LafayetteCollegeLibraries/spot/tree/master/app/services/spot/mappers/newspaper_mapper.rb
[Spot::Mappers::ShakespeareBulletinMapper]: /LafayetteCollegeLibraries/spot/tree/master/app/services/spot/mappers/shakespeare_bulletin_mapper.rb

```
bundle exec rails spot:ingest[<source>,</path/to/zipped_bag.zip>]
```

## metadata template

Work metadata is expected to be defined in a two-column CSV format, with multiple values delimited with a
semicolon (`;`)*. Example:

```
key,value
Title,Title of work
Author,Author One;Author Two
```


\* note: this may (read: probably should) change to a bar (`|`) in the future


## deeper dive

The importer architecture uses Curation Expert's [Darlingtonia] gem, as it was
seen as better than building out something from scratch. It can get a little
hairy to build out, so I figured a brain-dump might be useful in the future.

The chain of events works out to something like:

```
                          /-----> file
           /--> Parser --|
Importer -|               \-----> Mapper
           \--> RecordImporter -> InputRecord
```

An importer requires both a Parser and a RecordImporter. The Parser is
responsible for taking a file and sussing out records (in the case of
our [Bag parser], this will always be one record per file). The parser
will yield an InputRecord, which is essentially a vehicle to deliver
the attributes from the metadata (via the Mapper) into a new work object
(within RecordImporter).

Like I said, it's a little hairy, but breaking the process out into
components allows us to reuse parts (using this pattern lets us ingest
Bag files from multiple disparate sources while only requiring that we
write a new Mapper for each source).


[BagIt]: https://confluence.ucop.edu/display/Curation/BagIt
[Darlingtonia]: https://github.com/curationexperts/darlingtonia
[Bag parser]: /LafayetteCollegeLibraries/spot/blob/master/app/services/spot/importers/bag/parser.rb