Url templates are compiled with [geraintluff/uri-templates](https://github.com/geraintluff/uri-templates), which fully implements [RFC 6570](http://tools.ietf.org/html/rfc6570) level 4.

Read [the RFC](http://tools.ietf.org/html/rfc6570) for full documentation on the url template format.

## Examples

The following examples use the following inputs to demonstrate how different inputs are expanded.

```json
{
  "empty": "",
  "id": 123,
  "key": "abcdef",
  "string": "Hello World!",
  "path": "/foo/bar",
  "host": "http://example.com",
  "list": ["red", "green", "blue"],
  "object": { "category": "featured", "enabled": true },
}
```

### String Expansion

| Expression     | Expansion                        |
| -------------- | -------------------------------- |
| `{string}`     | `Hello%20World%21`               |
| `/photos/{id}` | `/photos/123`                    |
| `{path}`       | `%2Ffoo%2Fbar`                   |
| `{host}`       | `http%3A%2F%2Fexample.com`       |
| `{list}`       | `red,green,blue`                 |
| `{object}`     | `category,featured,enabled,true` |
| `{object*}`    | `category=featured,enabled=true` |

### Reserved Expansion (`+` prefix)

| Expression  | Expansion             |
| ----------- | --------------------- |
| `{+string}` | `Hello%20World!`      |
| `{+path}`   | `/foo/bar`            |
| `{+host}`   | `http://example.com`  |

### More

TODO: Document at least `/`, `?`, and `&`. Also, mention other options.
