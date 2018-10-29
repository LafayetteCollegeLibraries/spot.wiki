That autocomplete form field for Based Near is pretty nice, right? You'd like to add one for another field? Cool! Thanks to the work in [spot#71], this is relatively straight-forward (if requiring a bunch of steps).

[spot#71]: https://github.com/LafayetteCollegeLibraries/spot/pull/71

(Note: in this guide, we'll add support for LOC Subject Headings but we won't go into how to
add the values to a Questioning Authority `TableBasedAuthority`. Perhaps expect a guide soon?)

The steps!

- [Update your model](#update-your-model)
- [Update the form fields](#update-the-form-fields)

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

### Note on [`Spot::SolrizableResource`]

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

The purpose of `SolrizableResource#solrize` is that we're creating a tuple
(most of the time, sometimes it's a single value) for `Hyrax::DeepIndexingService` that provides
the URI and a label for the item.

```ruby
# [uri, { label: "String label$#{uri}" }]
[
  'http://id.loc.gov/authorities/subjects/sh85062079',
  { label: 'Horror in art$http://id.loc.gov/authorities/subjects/sh85062079' }
]
```

[`Hyrax::DeepIndexingService`]: https://github.com/LafayetteCollegeLibraries/spot/blob/edc495c/app/indexers/hyrax/deep_indexing_service.rb
[`Spot::SolrizableResource`]: https://github.com/LafayetteCollegeLibraries/spot/blob/f0934c3/lib/spot/solrizable_resource.rb

## update the form fields

Now that we're set-up on the back-end, we need to tell our form all about our new field.

First, let's tell our WorkForm object that the `subject_attributes` parameter is a-okay:

```ruby
# app/forms/hyrax/work_form.rb
module Hyrax
  class WorkForm < Hyrax::Forms::WorkForm
    # ...
    def self.build_permitted_params
      super.tap do |params|
        params << { subject_attributes: [:id, :_destroy] }
      end
    end
  end
end
```

Next, we need to add a partial that provides the form field:

```ruby
# app/views/records/edit_fields/_subject.html.erb
<%=
  f.input key,
  as: :controlled_vocabulary,
  input_html: {
    class: 'form-control ui-autocomplete-input',
    data: {
      'autocomplete-url' => '/authorities/search/local/subjects',
      'autocomplete' => key,
    },
  },
  wrapper_html: {
    data: {
      'autocomplete-url' => '/authorities/search/local/subjects',
      'field-name' => key
    }
  },
  required: f.object.required?(key)
%>
```

Note: the `wrapper_html` param is necessary to ensure that the controlled vocabulary input box
is added each time you click 'Add another Subject'.

Finally, we need to tell the Hyrax `autocomplete.es6` file to use the LinkedData field type for
our field. Annoyingly, the only way to update this is to copy the file locally and add your
field to the `switch` statement:

```diff
// app/assets/javascripts/hyrax/autocomplete.es6
import Default from './autocomplete/default'
import Resource from './autocomplete/resource'
import LinkedData from './autocomplete/linked_data'

export default class Autocomplete {
  /**
   * Setup for the autocomplete field.
   * @param {jQuery} element - The input field to add autocompete to
   * @param {string} fieldName - The name of the field (e.g. 'based_near')
   * @param {string} url - The url for the autocompete search endpoint
   */
  setup (element, fieldName, url) {
    switch (fieldName) {
      case 'work':
        new Resource(
          element,
          url,
          { excluding: element.data('exclude-work') }
        )
        break
      case 'collection':
        new Resource(
          element,
          url)
        break
      case 'based_near':
+     case 'subject':
        new LinkedData(element, url)
      default:
        new Default(element, url)
        break
    }
  }
}
```

And that's it! 