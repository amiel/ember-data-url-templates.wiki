ember-data-url-templates is an ember addon to allow building urls with url templates instead of
defining `buildURL` (as described in [RFC #4](https://github.com/emberjs/rfcs/pull/4)).

Url templates are compiled with [geraintluff/uri-templates](https://github.com/geraintluff/uri-templates),
which fully implements [RFC 6570](http://tools.ietf.org/html/rfc6570) (level 4).

## Documentation

* [[Installation / Getting Started|Getting-Started]]
* [[URI Template Format|URI-Template-Format]]
* [[Customizing Request Types|Request Types]]
* [[Defining Custom urlSegments|Custom-urlSegments]]
* [[query & queryRecord|query-and-queryRecord]]
* [[Other Resources|Other-Resources]]

## Example

```javascript
// adapters/comment
import Ember from "ember";
import DS from "ember-data";
import UrlTemplates from "ember-data-url-templates";

const { inject, computed } = Ember;

export default DS.RESTAdapter.extend(UrlTemplates, {
  urlTemplate: '{+host}/comments{/id}',
  createRecordUrlTemplate: '{+host}/users/{userId}/comments',

  session: inject.service(),

  urlSegments: {
    userId() {
      return this.get('session.userId'),
    },
  }
});
```
