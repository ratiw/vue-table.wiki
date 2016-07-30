# Sorting, Paging, and Page Sizing of Data
`vuetable` is just a view handling the display of the data returned from the server.
It doesn't do any real operation on sorting, paging, or filtering, but using those
available information to make the view shows appropriate states according to the
information.

`vuetable` will pass through those information via query string to the server for it
to process.

For sorting, it will pass `sort=` on the query string. The value of the sort key
will be constructed from the `sortOrder.sortField` and `sortOrder.direction`, separated
by `|` character.

For paging, `vuetable` will pass `page=` on the query string. The value of the page key
is from `currentPage` property.

For page size, `vuetable` will pass `per_page=` on the query string. The default value of the page size is 10, but you can override this by specifying the value via `per-page` property.

If you are using different keys for this purpose, you can specify them via `query-params`
property like so:
```html
	<div id="app">
	    <vuetable
	        api-url="/api/users"
	        :fields="columns"
	        :query-params="{ sort: 'sortorder', page: 'pageNo', perPage: 'pagesize'}"
	    ></vuetable>
    </div>
```

### Multi-column Sorting

Multi-column sorting state can be enabled by setting `multi-sort` prop value to `true`. Then the user can use
Alt+Click (Option+Click on mac) to work with multi-column sorting feature. If you would like to use other key
than the `alt`, use `multi-column-key` prop to specify one of the following value
- `alt` -- Alt / Option
- `ctrl` -- Ctrl / Control
- `meta` -- Window / Command
- `shift` -- Shift

### Initial Sorting Order

To provide initial sorting order, use `sort-order` prop to specify the default sorting column.
