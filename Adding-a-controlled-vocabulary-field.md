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

Then, update the property definition to include a `class_name` that'll we'll add later:

```ruby
class Work < ActiveFedora::Base
  # ...
  property :subject, predicate: ::RDF::Vocab::DC11.subject,
                     class_name: Spot::ControlledVocabularies::Subject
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

## create the property class

We added a mention to a `class_name` property in the model and now we need to create that class. 
What this is doing is replacing the standard property configuration with a subclass of
`ActiveTriples::Resource` that 1) defines a `solrize` method that produces a tuple like:

```ruby
# [uri, { label: "String label$#{uri}" }]
[
  'http://id.loc.gov/authorities/subjects/sh85062079',
  { label: 'Horror in art$http://id.loc.gov/authorities/subjects/sh85062079' }
]
```

and 2) assigns the predicate for the label. This looks like:

```ruby
# lib/spot/controlled_vocabularies/subject.rb
module Spot
  module ControlledVocabularies
    class Subject < ::ActiveTriples::Resource
      configure rdf_label: ::RDF::Vocab::MADS.authoritativeLabel

      def solrize
        return [rdf_subject.to_s] if rdf_label.first.to_s.blank? || rdf_label.first.to_s == rdf_subject.to_s
        [rdf_subject.to_s, { label: "#{rdf_label.first}$#{rdf_subject}" }]
      end
    end
  end
end
```

Note: this copies the work in [hyrax:lib/hyrax/controlled_vocabularies/location.rb]. This code pulls the first
value it finds for `rdf_label`, which can sometimes have multiple language values. We've added code in
our Language class to pull the preferred language (see: [spot:lib/spot/controlled_vocabularies/language.rb]).
In the future, we may make this a base class and only need future classes to subclass the base and configure the 
rdf_label predicate.

[hyrax:lib/hyrax/controlled_vocabularies/location.rb]: https://github.com/samvera/hyrax/blob/f3fcaea/lib/hyrax/controlled_vocabularies/location.rb
[spot:lib/spot/controlled_vocabularies/language.rb]: https://github.com/LafayetteCollegeLibraries/spot/blob/6e9b926/lib/spot/controlled_vocabularies/language.rb

## update the form fields

(todo!)