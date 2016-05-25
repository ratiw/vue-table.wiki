# Properties

Here are the list of properties that will allow you to customize the `vuetable` functionality.
You are only required to provide 2 properties which are `api-url` and `fields`. The rest is optional.

Property | Type | Default | Description
--- | --- | --- | ---
`api-url` | String | (_required_) | The URL of the api that `vuetable` will interact with.
`fields` | Array | (_required_) | The array of fields that would be mapped to the structure of data returned from the server.
`sort-order` | Object | `{ field: '', direction: 'asc' }` | The default sort order that `vuetable` should use when the data get rendered.
`per-page` | Number | `10` | The number of data to be requested per page.
`data-path` | String | `data` | The path into the JSON data structure that `vuetable` will use to refer to the actual data. See [Data Format (JSON)](https://github.com/ratiw/vue-table/wiki/Data-Format-(JSON)).
`pagination-path` | String | `links.pagination` | The path into the JSON data structure that `vuetable` will use to refer to the pagination information of the return data. See [Data Format (JSON)](https://github.com/ratiw/vue-table/wiki/Data-Format-(JSON)).
`ascending-icon` | String | `blue chevron up icon` | The css class(es) that will be rendered as ascending icon on the table column header
`descending-icon` | String | `blue chevron down icon` | The css class(es) that will be rendered as descending icon on the table column header
`item-actions` | Array | `[]` | The array of actions to be rendered as button inside special field named `actions`. See [Special Field](https://github.com/ratiw/vue-table/wiki/Special-Field).
`table-wrapper` | String | `null` | The parent DOM element that uses to wrap `vuetable` where the `loading` image should appear to cover the whole table while requesting data from the server.
`table-class` | String | `ui blue striped selectable celled stackable attached table` | The css class to be applied to the `table` element that `vuetable` will generate.
`loading-class` | String | `loading` | The css class to be applied during the request of data from server.
`show-pagination` | Boolean | `true` | Tells `vuetable` to display pagination or not.
`pagination-info-template` | String | `Displaying {from} to {to} of {total} items` | The pagination information to be shown. See [Customize the Pagination Info](https://github.com/ratiw/vue-table/wiki/Customize-the-Pagination-Info).
`pagination-info-no-template` | String | `No relevant data` | Text to be displayed when the total record of the requested data returned is zero. (The `total` field is zero)
`pagination-component` | String | `vuetable-pagination` | PaginationInfo component that `vuetable` will use to render the pagination.
`pagination-class` | String | `ui bottom attached segment grid` | The css class to be applied to the pagination section.
`pagination-info-class` | String | `left floated left aligned six wide column` | The css class to be applied to the pagination info section.
`pagination-component-class` | String | `right floated right aligned six wide column` | The css class to be applied to the pagination component section.
`query-params` | Object | `{ sort: 'sort', page: 'page', perPage: 'per_page' }` | The text key to be used as query string that will be sent to the server. See [Sorting, Paging, and Page Sizing of Data](https://github.com/ratiw/vue-table/wiki/Sorting,-Paging,-and-Page-Sizing-of-Data)
`append-params` | Array | `[]` | Additional parameters that `vuetable` should append to the query string when requesting data from the server. See [Appending Other Parameters to the Query String](https://github.com/ratiw/vue-table/wiki/Appending-Other-Parameters-to-the-Query-String)
`http-data` | Object | `{}` | Additional data that will be passed through the server during the AJAX call.
`http-options` | Object | `{}` | Same as `http-data`. See available options in [vue-resource doc](https://github.com/vuejs/vue-resource/blob/master/docs/http.md#options).
`pagination-config` | String | `paginationConfig` | Name of the method to be called automatically by `vuetable` to set pagination options
