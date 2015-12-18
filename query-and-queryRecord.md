
The entire query from `query` can be included in the url with `{?query*}`.

```javascript
// adapter
queryUrlTemplate: '/posts{?query*}'

store.query('post', { month: 6, year: 2015 });
// => /posts?month=6&year=2015
```

Or, selective keys from `query` can be used in the url.

```javascript
// adapter
queryUrlTemplate: '/blog/{category}{/year,month,day}'

store.query('post', { category: 'featured', year: 2015, month: 12 });
// => /blog/featured/2015/12
```

