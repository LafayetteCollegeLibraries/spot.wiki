That autocomplete form field for Based Near is pretty nice, right? You'd like to add one for another field? Cool! There are few steps involved to get started.

(Note: in this guide, we'll add support for LOC Subject Headings)

## Update your model

There are three places in the model that you'll have to update. First, add the property name
to the `WorkModel.controlled_properties` class attribute:

```ruby
class Work < ActiveFedora::Base
  class_attribute :controlled_properties
  self.controlled_properties = [:subject]
  # ...
end
```

Then, update the property definition to include a `class_name` of `Solr::SolrizableResource`:

```ruby
class Work < ActiveFedora::Base
  # ...
  property :subject, predicate: ::RDF::Vocab::DC11.subject,
                     class_name: Spot::SolrizableResource
  # ...
end
```

(Note: we're skipping indexing on the model-level, as our indexer will handle this.

Finally, we'll need to add a line to allow a `subject_attributes` property

```ruby
class Work < ActiveFedora::Base
  # ...
  id_blank = proc { |attributes| attributes[:id].blank? }
  accepts_nested_attributes_for :subject, reject_if: :id_blank, allow_destroy: true
end
```

Note: this needs to be at the bottom of the class. From the `Hyrax::BasicMetadata` mixin:

  > This must be mixed after all other properties are defined because no other
  > properties will be defined once accepts_nested_attributes_for is called

## Note on [`Spot::SolrizableResource`]

For storing both the URIs and labels of a value in Solr, we're using a slightly modified
version of [`Hyrax::DeepIndexingService`] that doesn't depend on the `Hyrax::BasicMetadata`
mixin. When we index our works, this service iterates through the fields defined in
`WorkClass.controlled_properties` and calls `#solrize` on them. Since the default
property class doesn't have a `#solrize` method, we need to provide a class that does.

Originally, I was planning to use an individual class for each property, but really, the
only thing that changes between the properties might be predicate used for the label.
So instead we're using a generalized class (Spot::SolrizableResource) that can be
extended to change the `rdf_label` property. By default, the following predicates are
checked:

  - RDF::Vocab::SKOS.prefLabel
  - RDF::Vocab::DC.title
  - RDF::RDFS.label
  - RDF::Vocab::SKOS.altLabel
  - RDF::Vocab::SKOS.hiddenLabel

If you need to change this, you can simply subclass SolrizableResource and configure
the rdf_label property:

```ruby
class SomeOtherResource < Spot::SolrizableResource
  configure rdf_label: RDF::URI('/some/other/predicate')
end
```

Also of note: SolrizableResource will find the first value of a preferred language (in our case, English)
for a value. I was finding that occasionally a non-English value was being stored, which won't work for us.
To change this, you can redefine the `preferred_language` private method to return a symbol for your
preferred language:

```ruby
class FrenchSolrizableResource < Spot::SolrizableResource
  private
  def preferred_language
    :fr
  end
end
```
[`Hyrax::DeepIndexingService`]: https://github.com/LafayetteCollegeLibraries/spot/blob/edc495c/app/indexers/hyrax/deep_indexing_service.rb
[`Spot::SolrizableResource`]: https://github.com/LafayetteCollegeLibraries/spot/blob/f0934c3/lib/spot/solrizable_resource.rb

## update the form fields

(todo!)