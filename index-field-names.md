When defining Work Type models, we're given the option to decide how a property is indexed.
This looks like:

```ruby
# /app/models/generic_work.rb
class GenericWork < ActiveFedora::Base
  property :title, predicate: ::RDF::Vocab::DC.title do |index|
    index.as :stored_searchable
  end
end
```

When we refer to these Solrized fields, in `app/controllers/catalog_controller.rb` for example, general
practice seems to point towards using the Solrizer gem's `.solr_name` method to convert the property name,
with the above symbols, into its appropriate string:

```ruby
# /app/controllers/catalog_controller.rb
class CatalogController < ApplicationController
  include Hydra::Catalog
  include Hydra::Controller::ControllerBehavior

  configure_blacklight do |config|
    # ... a lot of other config options

    config.add_index_field solr_name('title', :stored_searchable), label: 'Title'
    config.add_index_field solr_name('creator', :stored_searchable), label: 'Creator'
  end
end
```

While this is handy syntax, it's a lot of overhead, especially in instances where a certain field isn't being
used on the current page (`config.add_show_field` when the user is on the search results page, for instance).
In order to avoid so many calls to `solr_name` with each payload, we've decided to define these fields using
their Solrized names. This gets a little tricky back in our model definition where I haven't been able to locate a way to define the Solr field names other than a call to `index.as` within the block.

So with that understanding, I thought I'd copy this out from its definitions within 
[ActiveFedora::Indexing::DefaultDescriptors]. These are the suffices that are added when the symbols are passed
to `index.as` (and `solr_name`):

- `:stored_searchable`
  - `_tesim` (strings or text fields)
  - `_dtsim` (dates)
  - `_isim` (integers)
- `:searchable`
  - `_teim` (strings or text fields)
  - `_dtim` (dates)
  - `_iim` (integers)
- `:dateable` (fields stored as strings but we want indexed as dates (eg 'November 6th, 2012'))
  - `_dtsim` (dates)
- `:facetable`
  - `_sim`
- `:symbol`
  - `_ssim`
- `:sortable`
  - `_tei` (text fields)
  - `_si` (strings)
  - `_dti` (dates)
  - `_ii` (integers)
- `:stored_searchable`
- `:displayable`
- `:unstemmed_searchable`
- `:simple`

[ActiveFedora::Indexing::DefaultDescriptors]: https://github.com/samvera/active_fedora/blob/7e9c365/lib/active_fedora/indexing/default_descriptors.rb

